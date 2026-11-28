[← Back to README](../README.md)

# System Design

## 1. Monolith Architecture

A **monolith** is a single deployable application. It can still be split into **modules** (Inventory, Cart, Payment, Order), but they all run in the same process and share **one database**.

```mermaid
flowchart LR
    FE["Frontend<br/>(React SPA)"]

    subgraph Monolith["Monolith Backend"]
        INV["Inventory Module"]
        CART["Cart Module"]
        PAY["Payment Module"]
        ORD["Order Module"]
    end

    DB[("SQL Server<br/>single database")]

    FE -->|"HTTPS / REST"| Monolith
    Monolith -->|"transaction"| DB
```

| Module | Responsibility | Main tables |
| --- | --- | --- |
| Inventory | Products and stock levels | `Products` |
| Cart | Items the customer wants to buy | `Carts`, `CartItems` |
| Payment | Records payments for orders | `Payments` |
| Order | Creates orders and their line items | `Orders`, `OrderItems` |

Because every module talks to the **same database**, a business operation that touches several modules can be wrapped in **one local database transaction**. This is the biggest advantage of a monolith over microservices for data consistency: no distributed transactions or Sagas are needed.

---

## 2. ACID Transactions — Checkout Example

A **transaction** is a group of operations that the database treats as a single unit of work. Checkout is the classic example: it touches all four modules, and they must either **all succeed or all fail**.

### 2.1 The checkout flow

```mermaid
sequenceDiagram
    actor User
    participant FE as Frontend
    participant API as Monolith
    participant DB as SQL Server

    User->>FE: Click "Place order"
    FE->>API: POST /checkout
    API->>DB: BEGIN TRANSACTION

    rect rgb(235, 245, 255)
        Note over API,DB: All steps run inside ONE transaction
        API->>DB: 1. Inventory: decrement stock
        API->>DB: 2. Order: insert Order + OrderItems
        API->>DB: 3. Payment: insert Payment
        API->>DB: 4. Cart: delete CartItems
    end

    alt every step succeeded
        API->>DB: COMMIT
        API-->>FE: 201 Created (order id)
    else any step failed
        API->>DB: ROLLBACK
        API-->>FE: 409 / 400 error (nothing was changed)
    end
```

### 2.2 ACID applied to checkout

| Property | What it means | In the checkout |
| --- | --- | --- |
| **A**tomicity | All operations succeed, or none of them do. | If inserting the payment fails, the stock decrement and the new order are **undone**. There is never "stock removed but no order". |
| **C**onsistency | A transaction moves the database from one valid state to another; constraints are always respected. | `CHECK (Quantity >= 0)` prevents negative stock; foreign keys ensure a `Payment` always points to an existing `Order`. A violation aborts the whole transaction. |
| **I**solation | Concurrent transactions don't see each other's uncommitted work. | Two users buy the **last unit** at the same time. The first locks the product row; the second waits, then sees `Quantity = 0`, fails, and rolls back. Only one order is created. |
| **D**urability | Once committed, the data survives crashes and restarts. | After `COMMIT` returns, SQL Server has written the changes to the **transaction log** on disk. A power failure right after won't lose the order. |

### 2.3 T-SQL implementation

```sql
CREATE OR ALTER PROCEDURE dbo.Checkout
    @CartId           INT,
    @UserId           INT,
    @PaymentRef       NVARCHAR(100),   -- reference returned by the payment gateway
    @AuthorizedAmount DECIMAL(18,2)    -- amount the gateway actually authorized
AS
BEGIN
    SET NOCOUNT ON;
    SET XACT_ABORT ON;          -- any runtime error aborts and rolls back the whole transaction

    DECLARE @Items TABLE (ProductId INT PRIMARY KEY, Quantity INT NOT NULL);

    BEGIN TRY
        BEGIN TRANSACTION;

        -- 0. CART: the cart must belong to the caller
        IF NOT EXISTS (SELECT 1 FROM dbo.Carts WHERE Id = @CartId AND UserId = @UserId)
            THROW 50000, 'Cart not found.', 1;

        --    Snapshot the cart ONCE and lock it until COMMIT, so items can't be
        --    added or changed mid-checkout. GROUP BY merges duplicate product rows.
        INSERT INTO @Items (ProductId, Quantity)
        SELECT c.ProductId, SUM(c.Quantity)
        FROM   dbo.CartItems c WITH (UPDLOCK, HOLDLOCK)
        WHERE  c.CartId = @CartId
        GROUP  BY c.ProductId;

        DECLARE @ItemCount INT = @@ROWCOUNT;

        IF @ItemCount = 0
            THROW 50001, 'Cart is empty.', 1;

        -- 1. INVENTORY: decrement stock only where enough is available
        UPDATE p
        SET    p.Quantity = p.Quantity - i.Quantity
        FROM   dbo.Products p
        JOIN   @Items       i ON i.ProductId = p.Id
        WHERE  p.Quantity >= i.Quantity;

        IF @@ROWCOUNT <> @ItemCount
            THROW 50002, 'Insufficient stock for one or more items.', 1;

        -- 2. ORDER: create the order and its line items
        --    (prices can't change now: this transaction holds X locks on these Products rows)
        DECLARE @Total DECIMAL(18,2) =
            (SELECT SUM(i.Quantity * p.Price)
             FROM   @Items       i
             JOIN   dbo.Products p ON p.Id = i.ProductId);

        IF @Total <> @AuthorizedAmount
            THROW 50003, 'Order total does not match the authorized amount.', 1;

        INSERT INTO dbo.Orders (UserId, Total, Status, CreatedAt)
        VALUES (@UserId, @Total, 'Authorized', SYSUTCDATETIME());

        DECLARE @OrderId INT = SCOPE_IDENTITY();

        INSERT INTO dbo.OrderItems (OrderId, ProductId, Quantity, UnitPrice)
        SELECT @OrderId, i.ProductId, i.Quantity, p.Price
        FROM   @Items       i
        JOIN   dbo.Products p ON p.Id = i.ProductId;

        -- 3. PAYMENT: record the authorized payment for this order
        INSERT INTO dbo.Payments (OrderId, Amount, GatewayRef, AuthorizedAt)
        VALUES (@OrderId, @Total, @PaymentRef, SYSUTCDATETIME());

        -- 4. CART: empty the cart
        DELETE FROM dbo.CartItems WHERE CartId = @CartId;

        COMMIT TRANSACTION;     -- Durability: changes are now permanent

        SELECT @OrderId AS OrderId;
    END TRY
    BEGIN CATCH
        IF @@TRANCOUNT > 0
            ROLLBACK TRANSACTION;   -- Atomicity: undo every step above

        THROW;                      -- re-raise the error to the caller
    END CATCH
END;
```

Key points:

- `SET XACT_ABORT ON` guarantees that any error (constraint violation, deadlock, client timeout) rolls back the entire transaction — even a client timeout, where the `CATCH` block never runs.
- The cart is read **once** into `@Items` with `UPDLOCK, HOLDLOCK`: every later step uses the same snapshot, and concurrent edits to this cart wait until checkout commits. Reading `CartItems` again in each step would let an item added mid-checkout end up in the order without its stock being decremented. (Index `CartItems(CartId)` so only this cart's rows are locked.)
- The `UPDATE ... WHERE p.Quantity >= i.Quantity` is the **isolation** guard: checking and decrementing in one statement means the row lock makes concurrent checkouts for the same product wait, and the condition is re-checked after the first one commits.
- `@Total` is compared with `@AuthorizedAmount`: if a price changed between authorizing the payment and checking out, the order is aborted instead of recording an amount that was never authorized.
- `TRY / CATCH` + `ROLLBACK` is the **atomicity** guard: either all four modules' changes are saved, or none are.
- Two checkouts that lock the same products in a different order can **deadlock**. SQL Server rolls one back with error `1205`; the caller should simply retry.
- Add `UNIQUE (GatewayRef)` on `Payments`: a repeated request (double-click, client retry after a timeout whose commit actually succeeded) then fails instead of recording the same payment twice.

### 2.4 The same idea in C# (EF Core)

In a monolith, each module can use the **same `DbContext`**, so one transaction covers all of them:

```cs
public async Task<int> CheckoutAsync(
    int cartId, int userId, string paymentRef, decimal authorizedAmount, CancellationToken ct = default)
{
    // Required when EnableRetryOnFailure is configured; also retries deadlocks (error 1205)
    var strategy = _db.Database.CreateExecutionStrategy();

    return await strategy.ExecuteAsync(async () =>
    {
        _db.ChangeTracker.Clear();                                   // every attempt starts clean
        await using var tx = await _db.Database.BeginTransactionAsync(ct);

        var lines = await _cart.LockLinesAsync(cartId, userId, ct);  // Cart module: read once, locked
        await _inventory.ReserveStockAsync(lines, ct);               // Inventory module
        var order = await _orders.CreateAsync(userId, lines, ct);    // Order module

        if (order.Total != authorizedAmount)
            throw new PaymentMismatchException(order.Total, authorizedAmount);

        _payments.Record(order, paymentRef);                         // Payment module
        await _cart.ClearAsync(cartId, ct);                          // Cart module

        await _db.SaveChangesAsync(ct);
        await tx.CommitAsync(ct);   // no catch needed: disposing an uncommitted tx rolls it back
        return order.Id;            // the real id is only set after SaveChangesAsync
    });
}
```

The module methods that matter for correctness:

```cs
public record CartLine(int ProductId, int Quantity);

// Cart module: read the cart once and lock it until the transaction ends (same as @Items in T-SQL)
public async Task<List<CartLine>> LockLinesAsync(int cartId, int userId, CancellationToken ct)
{
    if (!await _db.Carts.AnyAsync(c => c.Id == cartId && c.UserId == userId, ct))
        throw new CartNotFoundException(cartId);

    var lines = await _db.CartItems
        .FromSql($"SELECT * FROM dbo.CartItems WITH (UPDLOCK, HOLDLOCK) WHERE CartId = {cartId}")
        .GroupBy(c => c.ProductId)
        .OrderBy(g => g.Key)
        .Select(g => new CartLine(g.Key, g.Sum(c => c.Quantity)))
        .ToListAsync(ct);

    if (lines.Count == 0)
        throw new EmptyCartException(cartId);

    return lines;
}

// Inventory module: check and decrement in ONE statement, like the T-SQL UPDATE
public async Task ReserveStockAsync(List<CartLine> lines, CancellationToken ct)
{
    foreach (var line in lines)   // sorted by ProductId: every checkout locks rows in the same order
    {
        var updated = await _db.Products
            .Where(p => p.Id == line.ProductId && p.Quantity >= line.Quantity)
            .ExecuteUpdateAsync(s => s.SetProperty(p => p.Quantity, p => p.Quantity - line.Quantity), ct);

        if (updated == 0)
            throw new InsufficientStockException(line.ProductId);
    }
}

// Payment module: link the entity, not order.Id (which is still 0 before SaveChangesAsync)
public void Record(Order order, string paymentRef) =>
    _db.Payments.Add(new Payment
    {
        Order        = order,
        Amount       = order.Total,
        GatewayRef   = paymentRef,
        AuthorizedAt = DateTime.UtcNow
    });
```

Key points:

- **One `DbContext` instance.** Every module must receive the *same* scoped instance from DI. If each module has its own `DbContext` type, they must share the connection and join the transaction with `Database.UseTransaction(...)`.
- **Atomic stock decrement.** The tempting version — load the product, check `Quantity`, set `Quantity -= n` — is a lost-update race: two requests both read `1`, both pass the check, and both save `0`, so the `CHECK` constraint never fires. `ExecuteUpdateAsync` (EF Core 7+) does the check and the decrement in one `UPDATE`, exactly like the T-SQL. It runs immediately on the same connection, so it is part of `tx`. (A `rowversion` concurrency token is the alternative.)
- **Link entities, not ids.** With an identity key, `order.Id` stays `0` until `SaveChangesAsync`. Setting `payment.Order = order` lets EF fill in the foreign key when it saves.
- **Execution strategy.** With `EnableRetryOnFailure`, `BeginTransactionAsync` throws unless it runs inside `CreateExecutionStrategy().ExecuteAsync(...)`. The strategy retries the whole unit on transient errors (including deadlocks); `ChangeTracker.Clear()` stops a retry from re-sending the failed attempt's entities.
- **No `catch` / `RollbackAsync`.** `await using` rolls back an uncommitted transaction when it is disposed. An explicit `RollbackAsync` on a broken connection can throw and hide the original error.

> **Note — external payment gateways:** a call to Stripe, PayPal, etc. is **not** part of the SQL Server transaction and cannot be rolled back by it. A common approach is to authorize the payment first, run the transaction above with the authorized amount to record it, **void** the authorization if the transaction fails, and capture it once the order is confirmed. In microservices (one database per service) this cross-module consistency is handled with patterns like **Saga** and **Outbox** instead of a single ACID transaction.

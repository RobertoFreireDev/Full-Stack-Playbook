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
| Cart | Items the customer wants to buy | `CartItems` |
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
    @CartId    INT,
    @UserId    INT,
    @PaymentRef NVARCHAR(100)   -- reference returned by the payment gateway
AS
BEGIN
    SET NOCOUNT ON;
    SET XACT_ABORT ON;          -- any runtime error aborts and rolls back the whole transaction

    BEGIN TRY
        BEGIN TRANSACTION;

        -- 1. INVENTORY: decrement stock only where enough is available
        UPDATE p
        SET    p.Quantity = p.Quantity - c.Quantity
        FROM   dbo.Products  p
        JOIN   dbo.CartItems c ON c.ProductId = p.Id
        WHERE  c.CartId = @CartId
          AND  p.Quantity >= c.Quantity;

        IF @@ROWCOUNT <> (SELECT COUNT(*) FROM dbo.CartItems WHERE CartId = @CartId)
            THROW 50001, 'Insufficient stock for one or more items.', 1;

        -- 2. ORDER: create the order and its line items
        DECLARE @Total DECIMAL(18,2) =
            (SELECT SUM(c.Quantity * p.Price)
             FROM   dbo.CartItems c
             JOIN   dbo.Products  p ON p.Id = c.ProductId
             WHERE  c.CartId = @CartId);

        INSERT INTO dbo.Orders (UserId, Total, Status, CreatedAt)
        VALUES (@UserId, @Total, 'Paid', SYSUTCDATETIME());

        DECLARE @OrderId INT = SCOPE_IDENTITY();

        INSERT INTO dbo.OrderItems (OrderId, ProductId, Quantity, UnitPrice)
        SELECT @OrderId, c.ProductId, c.Quantity, p.Price
        FROM   dbo.CartItems c
        JOIN   dbo.Products  p ON p.Id = c.ProductId
        WHERE  c.CartId = @CartId;

        -- 3. PAYMENT: record the payment for this order
        INSERT INTO dbo.Payments (OrderId, Amount, GatewayRef, PaidAt)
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

- `SET XACT_ABORT ON` guarantees that any error (constraint violation, deadlock, timeout) rolls back the entire transaction.
- The `UPDATE ... WHERE p.Quantity >= c.Quantity` is the **isolation** guard: the row lock makes concurrent checkouts for the same product wait, and the condition is re-checked after the first one commits.
- `TRY / CATCH` + `ROLLBACK` is the **atomicity** guard: either all four modules' changes are saved, or none are.

### 2.4 The same idea in C# (EF Core)

In a monolith, each module can use the **same `DbContext`**, so one transaction covers all of them:

```cs
public async Task<int> CheckoutAsync(int cartId, int userId, string paymentRef)
{
    await using var tx = await _db.Database.BeginTransactionAsync();

    try
    {
        await _inventory.ReserveStockAsync(cartId);                     // Inventory module
        var order = await _orders.CreateFromCartAsync(cartId, userId);  // Order module
        await _payments.RecordAsync(order.Id, order.Total, paymentRef); // Payment module
        await _cart.ClearAsync(cartId);                                 // Cart module

        await _db.SaveChangesAsync();
        await tx.CommitAsync();
        return order.Id;
    }
    catch
    {
        await tx.RollbackAsync();
        throw;
    }
}
```

> **Note — external payment gateways:** a call to Stripe, PayPal, etc. is **not** part of the SQL Server transaction and cannot be rolled back by it. A common approach is to authorize the payment first, run the transaction above to record it, and **void/refund** the authorization if the transaction fails. In microservices (one database per service) this cross-module consistency is handled with patterns like **Saga** and **Outbox** instead of a single ACID transaction.

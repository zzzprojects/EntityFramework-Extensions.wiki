## BulkSaveChanges
**INSERT**, **UPDATE** and **DELETE** entities from the DbContext using Bulk Operations.

BulkSaveChanges is the **upgraded** version of SaveChanges.

Support all kinds of assocations and inheritance (TPC, TPH and TPT).

```csharp
// Upgrade SaveChanges performance with BulkSaveChanges
var context = new CustomerContext();
// ... context code ...

// Easy to use
context.BulkSaveChanges();

// Easy to customize
context.BulkSaveChanges(operation => operation.BatchSize = 1000);
```


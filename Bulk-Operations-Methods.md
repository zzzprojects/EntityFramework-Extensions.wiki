## BulkInsert
**INSERT** entities in a database table or a view.

```csharp
context.BulkInsert(customers);

// Customize operation.
context.BulkInsert(customers, operation => operation.BatchSize = 1000 );
```

## BulkUpdate
**UPDATE** entities in a database table or a view.

```csharp
context.BulkUpdate(customers);

// Customize operation.
context.BulkUpdate(customers, operation => {
 operation.BatchSize = 1000;
 operation.ColumnPrimaryKeyExpression = customer => customer.Code;
});
```

## BulkDelete
**DELETE** entities in a database table or a view.

```csharp
context.BulkDelete(customers);

// Customize operation.
context.BulkDelete(customers, operation => {
 operation.BatchSize = 1000;
 operation.ColumnPrimaryKeyExpression = customer => customer.Code;
});
```
## BulkMerge
**UPSERT** operation. **INSERT** new entities and **UPDATE** entities matching the primary key in a database table or a view.

```csharp
context.BulkMerge(customers);

// Customize operation.
context.BulkMerge(customers, operation => {
 operation.BatchSize = 1000;
 operation.ColumnPrimaryKeyExpression = customer => customer.Code;
});
```
## DeleteFromQuery
**DELETE** rows directly in a database table or a view using Lambda Expressions without loading entities in the DbContext.

```csharp
var context = new CustomerContext();

// DELETE all customers that are inactive for more than 2 years
context.Customers
 .Where(x => x.LastLogin < DateTime.Now.AddYears(-2))
 .DeleteFromQuery();

// Customize operation
context.Customers
 .Where(x => x.LastLogin < DateTime.Now.AddYears(-2))
 .DeleteFromQuery(operation => operation.BatchSize = 100);
```

## UpdateFromQuery
**UPDATE** rows directly in a database table or a view using Lambda Expressions without loading entities in the DbContext.

```csharp
// UPDATE all customers that are inactive for more than 2 years
// SET status active to false
context.Customers
 .Where(x => x.Actif && x.LastLogin < DateTime.Now.AddYears(-2))
 .UpdateFromQuery(x => new Customer {Actif = false});
```

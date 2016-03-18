_Under Construction_

- <a href="#globalinstance-setting">Global/Instance Setting</a>
- <a href="#auditing">Auditing</a>
- <a href="#executingexecuted-events">Executing/Executed Events</a>
- <a href="#logging">Logging</a>
- <a href="#transient-error">Transient Error</a>

## Global/Instance Setting
Set your configurationg globally (for all instances) or by instance.

```csharp
// Set Global Configuration
BulkOperationManager.BulkOperationBuilder = operation => operation.BatchSize = 1000;

// Set Instance Configuration
using (var ctx = new EntitiesContext())
{
	ctx.BulkSaveChanges(list, operation =>
	{
		operation.BatchSize = 1000;
	});
}
```

## Auditing
Audit what happen in your database when a bulk operation is being executed. Know which action has been performed, when and what value has been modified (old and new value).

**Properties:**
- UseAudit
- AuditMode

```csharp
List<AuditEntry> auditEntries = new List<AuditEntry>();
using (var ctx = new EntitiesContext())
{
	ctx.BulkSaveChanges(list, operation =>
	{
		operation.UseAudit = true;
		operation.BulkOperationExecuted = bulkOperation => auditEntries.AddRange(bulkOperation.AuditEntries);
	});
}

foreach (var entry in auditEntries)
{
	foreach (var value in entry.Values)
	{
		var oldValue = value.OldValue;
		var newValue = value.NewValue;
	}
}
```

## Executing/Executed Events
Customize bulk operations before and after the bulk operation is executed.

**Properties:**
- BulkOperationExecuting
- BulkOperationExecuted

```csharp
using (var ctx = new EntitiesContext())
{
	ctx.BulkSaveChanges(operation =>
	{
		operation.UseAudit = true;
		operation.BulkOperationExecuting = bulkOperation => { /* configuration */ };
		operation.BulkOperationExecuted = bulkOperation =>  { /* configuration */ };
	});
}
```

## Logging
Log everything happening in your database.

**Properties:**
- Log
- UseLogDump
- LogDump

```csharp
StringBuilder logger = new StringBuilder();
using (var ctx = new EntitiesContext())
{
	ctx.BulkSaveChanges(operation =>
	{
		operation.Log += s => logger.AppendLine(s);
	});
}
```

## Transient Error
Manage how transient error should be handled.

**Properties:**
- RetryCount
- RetryInterval

```csharp
using (var ctx = new EntitiesContext())
{
	ctx.BulkSaveChanges(operation =>
	{
		// Retry 3 times when a transient error occurs
		operation.RetryCount = 3;

		// Retry after 100 ms if a transient error occurs
		operation.RetryInterval = new TimeSpan(100);
	});
}
```

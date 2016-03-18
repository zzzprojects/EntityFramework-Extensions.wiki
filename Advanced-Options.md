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
var bulk = new BulkOperation(connection);
bulk.BatchSize = 100;
```

## Auditing
Audit what happen in your database when a bulk operation is being executed. Know which action has been performed, when and what value has been modified (old and new value).

**Properties:**
- UseAudit
- AuditMode

```csharp
List<AuditEntry> auditEntries = null;
using (var ctx = new EntitiesContext())
{
	ctx.BulkInsert(list, operation =>
	{
		operation.UseAudit = true;
		operation.BulkOperationExecuted = bulkOperation => auditEntries = bulkOperation.AuditEntries;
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
List<AuditEntry> entries;

bulk.BulkOperationExecuting += operation => operation.UseAudit = true;
bulk.BulkOperationExecuted += operation => entries = operation.AuditEntries;

bulk.BulkMerge(dt);
```

## Logging
Log everything happening in your database.

**Properties:**
- Log
- UseLogDump
- LogDump

```csharp
// Log using an event every time an action occurs
bulk.Log += s => sb.AppendLine(s);

// Log automatically and get result for all actions from LogDump property
bulk.UseLogDump = true;
bulk.BulkMerge(dt);
var log = bulk.LogDump;
```

## Transient Error
Manage how transient error should be handled.

**Properties:**
- RetryCount
- RetryInterval

```csharp
// Retry 3 times when a transient error occurs
bulk.RetryCount = 3;

// Retry after 100 ms if a transient error occurs
bulk.RetryInterval = new TimeSpan(100);
```

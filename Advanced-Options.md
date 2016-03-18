_Under Construction_

- <a href="#globalinstance-setting">Global/Instance Setting</a>
- <a href="#auditing">Auditing</a>
- <a href="#automapping">AutoMapping</a>
- <a href="#case-sensitive">Case Sensitive</a>
- <a href="#command-parameter">Command Parameter</a>
- <a href="#connection">Connection</a>
- <a href="#executingexecuted-events">Executing/Executed Events</a>
- <a href="#logging">Logging</a>
- <a href="#outputreturn-value">Output/Return Value</a>
- <a href="#primary-key">Primary Key</a>
- <a href="#sql-formula">SQL Formula</a>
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
// Perform audit
bulk.UseAudit = true;
bulk.BulkMerge(dt);
var auditEntries = bulk.AuditEntries;

// Customize which columns to include at BulkOperation level
// AuditModeType: IncludeAll, ExcludeAll
bulk.AuditMode = AuditModeType.IncludeAll; // Default Value

// Customize which columns to include at Column level
// ColumnMappingAuditModeType: Inherit, Include, Exclude
var column = new ColumnMapping("Name");
column.AuditMode = ColumnMappingAuditModeType.Inherit; // Default Value
```

## AutoMapping
- If no **DestinationTableName** is specified, the value is resolved from the data source.
- If no **Column Mapping** is specified, columns are mapped automatically using database columns.
- If no **Primary Key** is specified, the primary key of the database table is used.

```csharp
var bulk= new BulkOperation(connection);
bulk.BulkMerge(dt);

// Customize AutoMap
bulk.AutoMap = AutoMapType.ByName; // default value
bulk.AutoMap = AutoMapType.ByOrdinal;
bulk.AutoMap = AutoMapType.ByIndexerName;
```

## Case Sensitive
Use case sensitive option to choose how names should be compared within the source and destination columns.

```csharp
var bulk = new BulkOperation(connection);
bulk.CaseSensitive = CaseSensitiveType.SourceInsensitive;
bulk.ColumnMappings.Add("cOdE", "Code");
bulk.BulkMerge(dt);

// Customize CaseSensitive at BulkOperation level
// Sensitive, Insensitive, DestinationInsensitive, SourceInsensitive
bulk.CaseSensitive = CaseSensitiveType.Sensitive; // Default Value

// Customize CaseSensitive at Column Level
// Inherit, Sensitive, Insensitive, DestinationInsensitive, SourceInsensitive
var column = new ColumnMapping("Name");
column.CaseSensitive = ColumnMappingCaseSensitiveType.Inherit;
```

## Command Parameter
Easily customize parameter's names used in DbCommand to follow your company naming convention.

**Properties:**
- CommandParameterAddRowIndex
- CommandParameterPrefix
- CommandParameterSuffix

```csharp
// Add the source row index
bulk.CommandParameterAddRowIndex = true;
// Add prefix
bulk.CommandParameterPrefix = "ZZZ";
// Add suffix
bulk.CommandParameterSuffix = "Projects";
```

## Connection
Choose to set your connection from config or code.

**Properties:**
- Connection
- ConnectionName
- ConnectionString
- ConnectionFactory

```csharp
// Basic Connection
var bulk = new BulkOperation(connection);
bulk.Connection = connection;

// Advanced Connetion
bulk.ConnectionName = "ConnectionStringName";
bulk.ConnectionString = connection.ConnectionString;
bulk.ConnectionFactory = () => connection;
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

## Output/Return Value
Output database value to the source after a bulk operation is executed.

```csharp
// Output newly inserted identity value after an insert
bulk.ColumnMappings.Add("CustomerID", ColumnMappingDirectionType.Output);

bulk.BulkInsert(dt);
```

## Primary Key
Customize how primary key is managed.
**Properties:**
- AllowDuplicateKeys
- AllowUpdatePrimaryKeys
- InsertIfNotExists

```csharp
// Allows to perform update with many duplicate primary keys in the source
bulk.AllowDuplicateKeys = true; // Default value = false

// Allows to update the primary keys values
bulk.AllowUpdatePrimaryKeys = true; // Default value = false

bulk.BulkMerge(dt);

// Insert only rows not matching the primary key without updating existing rows
bulk.InsertIfNotExists = true;  // Default value = false

bulk.BulkInsert(dt);
```

## SQL Formula
Map columns using a SQL Formula.

Use StagingTable alias to create a formula

**Properties:**
- FormulaType
- FormulaInsert
- FormulaUpdate
- FormulaPrimaryKeyDelete
- FormulaPrimaryKeyMerge
- FormulaPrimaryKeySynchronize
- FormulaPrimaryKeyUpdate

```csharp
// Use Internal formula
column.FormulaType = ColumnMappingFormulaType.UpdateIfNotNull

// Use custom formula
column.FormulaInsert = "ISNULL(StagingTable.FirstName, StagingTable.Name)";

// Use custom formula with primary keys
column.FormulaPrimaryKeyDelete = "'ZZZ_' + StagingTable.Code";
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

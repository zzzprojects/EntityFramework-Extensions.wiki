## Description
Oracle is almost here!

On 2016-08-08, we released the support for Oracle in **BETA**.

We run over 3000 unit tests but due to the complexity of Oracle, we need your help to ensure the stability of this provider.

## Which Oracle provider is supported?
For Entity Framework, only [DevArt](https://www.devart.com/dotconnect/oracle/) provider is currently supported.
For Bulk Operations, [DevArt](https://www.devart.com/dotconnect/oracle/)and [Oracle.DataAccess](http://www.oracle.com/technetwork/topics/dotnet/index-085163.html) is supported

## How long the BETA will last?
We expect the BETA to last three weeks.

However, it will take as long as it should take to make it stable.

## I want to test, how can I download the Oracle BETA version?
Simply download the BETA version of the library as you usually do
- Entity Framework (3.10.0): https://www.nuget.org/packages/Z.EntityFramework.Extensions/
- Bulk Operations (2.10.0): https://www.nuget.org/packages/Z.BulkOperations/

The Oracle BETA is already part of the library.

A Global Temporary Table "ZZZPROJECTS_SEQUENCE_INDEX_V1" has been created! Why?
Creating and dropping table in way longer in Oracle than SQL Server. Our library is currently requiring this table to improve the performance.

The INSERT is currently in review, so this table may not be any more required in the future.

## I did some benchmark, why do I get very small performance improvement?
Most people that make benchmarking always forget to call the library a first time. Like Entity Framework first load which may take some seconds, our library also needs to JIT compile and cache model information.

With few records, is true our library is currently slower than Entity Framework however with 10,000 records, you can expect BulkSaveChanges to be at least 10x faster than SaveChanges and BulkInsert to be at least 30x faster.

## Will the performance will be even faster in the future?
There is still a lot of possible improvement for Oracle, but we are currently looking for stability over performance.

We are constantly working on performance.

## Can I install the BETA in a production environment?

Unless for testing purpose, it's highly not recommended! The BETA should not last very long, and we expect to close it at the end of the August.

## Which column type is supported?
- BLOB
- CHAR
- CLOB
- DATE
- FLOAT
- INTEGER
- INTERVAL YEAR TO MONTH
- INTERVAL DAY TO SECOND
- NCHAR
- NCLOB
- NUMBER
- NVARCHAR2
- RAW
- ROWID
- TIMESTAMP
- VARCHAR2

## Which column type is **NOT** supported?
- BFILE
- LONG
- LONG RAW

_We are not sure yet if they will ever be supported!_

## Which common error may I found?
We expect most error will come about unsupported types:
- Type not supported yet (LazyType): {0}
- Type not supported yet (LazyDbType): {0}
- ORA-00907: missing right parenthesis

While these errors have very easy to fix, they are harder to find.

## I have found a bug! What should I do?
Please report us any errors directly: info@zzzprojects.com

Fixing issue reported will be our priority #1, so you can expect a new release under 24h.
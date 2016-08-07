## Description
Oracle is almost here!

On 2016-08-08, we released the first BETA version for Oracle support.

We run over 3000 unit tests but due to the complexity of Oracle, we need your help to ensure the stability of this provider.

## Which Oracle provider is supported?
For Entity Framework, only [DevArt](https://www.devart.com/dotconnect/oracle/) provider is currently supported.

## How long the BETA will last?
We expect the BETA to last two weeks.

However, it will take as long as it should take to make it stable.

## Can I install the BETA in a production environment?

Unless for testing purpose, it's highly not recommended! The BETA should not last very long.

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

## Which common error may I found?
We expect most error will come for unsupported types.
- Type not supported yet (LazyType): {0}
- Type not supported yet (LazyDbType): {0}

While these errors have very easy to fix, they are harder to find.

## I have found a bug! What should I do?
Please report us directly any errors you find: info@zzzprojects.com
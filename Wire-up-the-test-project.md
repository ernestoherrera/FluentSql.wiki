In order for the FluentSql test project to work, it needs a connection string and a database. The connection string values can be assigned in the following test project file: FluentSql/FluentSql.Tests/Support/TestConstants.cs
The database user needs to have enough rights to CREATE and DROP a database. Moreover, a database must already exists, a full test database can be created by running the following SQL script that is located here: FluentSql/SqlServer_CreateTestDatabase.sql

Once these two requirements are set the test project will work.
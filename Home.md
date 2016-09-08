**Welcome to the FluentSql wiki!**

FluentSql has a Dapper dependency, and it has been tested with Dapper versions 1.4 to 1.52.

FluentSql reads the database(s) metadata, so it can produce the Sql queries without having to rely on model attributes. On system start up, FluentSql needs to be initialized. The easiest way to initialize FluentSql is by using the database connection object.

    var mapper = new EntityMapper(dbConnecRtion);

This line of code will do the following

1. Read the database metadata that is specified in the connection object. FluentSql collects information about every single column of every table.
2. Search the executing libraries for types that match the database table names. A preferred method, is to provide the assembly where the Models that correspond to the database tables.
3. FluentSql puts the above information in a dictionary for runtime use. 

For a more complex initialization example, please refer to the Bootstrap.cs file in the test project.

**Coding**

FluentSql provides the EntityStore class that helps with the simple quering tasks like asynchronous / synchronous gets. It also provides methods to get the query object to do more complex querying.

    var store = new EntityStore(_dbConnection);
    var customer = store.GetSingle<Customer>(c => c.Id == 1);
    var employee = store.GetSingle<Employee>(e => e.UserName == "srogers");


for more complex queries one can use the GetSelectQuery method:

     var selectQuery = store.GetSelectQuery<Order>()  
                            .JoinOn<Employee>((o, e) => e.Id == o.EmployeeId)  
                            .OrderBy(o => o.OrderDate)  
                            .OrderBy<Employee>(e => e.LastName);  

Here is a transaction example:

            using (var dbTran = _store.DbConnection.BeginTransaction())
            {
                var selectQuery = _store.GetSelectQuery<Employee>()
                                        .Where(e => e.Id == 25);

                var employees = _store.ExecuteQuery<Employee>(selectQuery, dbTran);

                Xunit.Assert.NotNull(employees);

                var employee25 = employees.FirstOrDefault();

                Xunit.Assert.NotNull(employee25);

                var deleteQuery = _store.GetDeleteQuery<Employee>()
                                        .Where(e => e.Id == 25);

                var iDeleted = _store.ExecuteScript(deleteQuery.ToSql(), deleteQuery.Parameters, dbTran, CommandType.Text);

                Xunit.Assert.True((int)iDeleted == 1);

                var insertQuery = _store.GetInsertQuery<Employee>(employee25);

                var insertedEntities = _store.ExecuteQuery<Employee>(insertQuery, dbTran);

                Xunit.Assert.NotNull(insertedEntities);

                var insertedEntity = insertedEntities.FirstOrDefault();

                Xunit.Assert.NotNull(insertedEntity);
                Xunit.Assert.IsType<Employee>(insertedEntity);
                Xunit.Assert.True(insertedEntity.Id != 25);

                dbTran.Commit();
            }


Please refer to the Test project for code samples.



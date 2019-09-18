# Brief introduction to Slick
There are numerous libraries to make SQL calls to database using JDBC (_Java Database Connectivity_), which is the standard API in the JVM world to access relational databases. 

[Slick](http://slick.lightbend.com) is is a database query and access library for Scala that provides an abstraction over JDBC.  Slick lets you access data from a relational database, and the experience is like dealing with *collections* rather than a database.  Although, in the background, it auto-generates SQL queries.

For example, consider the following lines of code:
<!-- code -->
```scala
    val q = for {
      user <- users if user.name == "bob@gmail.com"
    } yield (user.name, user.creationTime)
```
This will generate an SQL command in the background as follows:

<!-- code -->
```sql
select user.name, user.creationTime from users  
where user.name='bob@gmail.com' 
```

There are advantages in modeling data in the preceding manner as the code is less verbose. However, I personally prefer the plain old SQL way, as I have realized that as the project grows bigger, it is easier to maintain and configure SQL rather than the automatic generator. Although Slick has evolved over time to be performant, there can be situations where the query generated in the background is not very optimized.

To Slick's credit, it also provides an API to access a database using plain old SQL. The implementation for the getUserByEmail method in UserDao.scala is as follows:

    //UserDao.scala 
    case class UserAuth(email:String, passwdHash:String, 
    creationTime:Long) 
 
    @Singleton 
    class UserDao @Inject()(protected val dbConfigProvider:  
    DatabaseConfigProvider) extends
    HasDatabaseConfigProvider[JdbcProfile]  { 
      import profile.api._ 
      implicit val getUserResult = GetResult(r =>
       UserAuth(r.nextString, r.nextString, r.nextLong())) 
 
       def getUserByEmail(email:String): Future[Option[UserAuth]] = { 
         db.run(sql"select email, passwdHash, creationTime from users 
         where email = $email".as[UserAuth].headOption) 
       } 
        //... 
     } 
UserDao takes one constructor argument:

DatabaseConfigProvider—This is a means to access DatabaseConfig. DatabaseConfig helps us access the driver and the database.
For the dependency injection to work to obtain DatabaseConfigProvider in our class, it is required that our class extends the HasDatabaseConfigProvider trait. The dependency injection will not work if we do not mix in this trait.

Inside the getUserByEmail method, we write our plain old SQL query using the sql interpolator.

The sql interpolator is special; it automatically creates a PreparedStatement out of our query and sets the value.
In our case, it would generate a prepared statement: select email, passwdHash, creationTime from users where email=?, and then set the value in PreparedStatement with an $email value.

It is advisable to use PreparedStatement when querying a database as it prevents SQL injection attacks. If you do not use PreparedStatement, but rather proceed with string appending, then one could be prone to attacks where the value of the preceding $email could rather contain a subquery that could drop the table instead of being a legitimate email string.
With PreparedStatement, the value would be verified to match the expected datatype of the column.
To learn more about the SQL injection and the means to prevent it using PreparedStatement, refer to https://en.wikipedia.org/wiki/SQL_injection and https://en.wikipedia.org/wiki/Prepared_statement.

Coming back to our code, once the PreparedStatement is executed, we map the result row to UserAuth by doing as[UserAuth], please refer to the following command:

db.run(sql"select email, passwdHash, creationTime from users where email = $email".as[UserAuth]
as[UserAuth] let's easily convert the ResultSet (database row) that the driver provides to our Scala objects. For this to happen, we need to tell Slick about column mapping of the response row to the field in our Scala class. This happens via the implicit GetResult parameter that is provided as an implicit argument to the as[UserAuth] method. We provide the column mapping of the response to our Scala class as follows:

   implicit val getUserResult = GetResult(r =>  
   UserAuth(r.nextString, r.nextString, r.nextLong())) 
In our query, when we provide the order of columns in the SELECT statement, select email, passwdHash, creationTime, we need to adhere to the same order while extracting the data from the row by doing r.nextString, r.nextString, r.nextLong(), ultimately constructing the UserAuth object.
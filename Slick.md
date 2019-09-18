## Brief introduction to Slick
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
## Using Slick to manually write SQL

Often there are advantages in interacting with the DB via the familiar collection API. However, there are times (e.g. code clarity or performance) when it is desirable create your own SQL directly. 
To this end Slick also provides an API to access a database using plain old SQL. 

There are several ways to directly make sql statements using Slick, probably the simplest is to using the `sqlu` interpolator to make a prepared statement from with a literal SQL string:

<!-- code -->
```scala
  def createCoffees: DBIO[Int] =
    sqlu"""create table coffees(
      name varchar not null,
      sup_id int not null,
      price double not null,
      sales int not null,
      total int not null,
      foreign key(sup_id) references suppliers(id))"""

  def createSuppliers: DBIO[Int] =
    sqlu"""create table suppliers(
      id int not null primary key,
      name varchar not null,
      street varchar not null,
      city varchar not null,
      state varchar not null,
      zip varchar not null)"""

  def insertSuppliers: DBIO[Unit] = DBIO.seq(
    // Insert some suppliers
    sqlu"insert into suppliers values(101, 'Acme, Inc.', '99 Market Street', 'Groundsville', 'CA', '95199')",
    sqlu"insert into suppliers values(49, 'Superior Coffee', '1 Party Place', 'Mendocino', 'CA', '95460')",
    sqlu"insert into suppliers values(150, 'The High Ground', '100 Coffee Lane', 'Meadows', 'CA', '93966')"
  )
``` 

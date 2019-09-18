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

## Slick evolutions
When you are using Slick in a Play application
If you notice, we have not provided the table creation queries of our schema. To do this automatically on application start-up, we use the play-slick evolutions plugin.

Our folder structure looks like:

    ├── conf
    │ ├── application.conf
    │ ├── evolutions
    │ │ └── default
    │ │ └── 1.sql
    │ └── routes
By convention, we will create the 1.sql file in the conf/evolutions/{database-name}/ directory. In our case, it is in the conf/evolutions/default/ folder.

The default folder signifies the database namespace to be used while executing 1.sql. The tables created in evolutions/default/1.sql will be persisted in the default database. Please refer to the following code:

    # --- !Ups 
 
    create table users (email VARCHAR NOT NULL PRIMARY KEY,passwdHash  
    VARCHAR NOT NULL, creationTime BIGINT NOT NULL ); 
 
    create table tokens(key VARCHAR NOT NULL  PRIMARY KEY , token
    VARCHAR NOT NULL UNIQUE , validTill BIGINT NOT NULL) 
 
    # --- !Downs 
 
    drop table users; 
    drop table tokens; 
The !Ups contents of this file will be executed only the first time the application starts. It will not be executed if the application restarts in the future (unless the file content gets changed).

The way it works is as follows:

Play creates a meta-table PLAY_EVOLUTIONS in our database where it maintains the meta information
In future, if we create the 2.sql file in the evolutions/default folder, then, during the next start-up of the application:
It will execute the !Ups section of the 2.sql file.
Suppose, in later releases, the contents of 2.sql have changed. In such cases, play will execute the !Downs section of the 2.sql file and then !Ups on 2.sql to ensure that the database is in sync with the codebase.
If the contents of 2.sql do not change, no query will be executed from the file.
The Play evolution plugin will execute 3.sql in case it is created in future.

To summarize:

!Ups describes our DDL and DML
!Downs describes how to revert them
With the help of PlaySlick Evolutions, these database queries become part of the application lifecycle. For this to happen, the following things need to be configured:

    slick.dbs.default.driver="slick.driver.H2Driver
    $"slick.dbs.default.db.driver="org.h2.Driver"
    slick.dbs.default.db.url="jdbc:h2:~/h2"
    slick.dbs.default.db.user=saslick.dbs.default.db.password=""
In our application.conf, we provide the driver and database settings to PlaySlick. Notice the word default in the preceding statements, which represent the connection to the default namespace of db.

We have provided a brief description of all the things we have used in building the preceding auth-app microservice. You can browse through the full codebase at https://github.com/scala-microservices-book/book-examples/tree/master/chapter-4/auth-app.

## How is Agile Data different?

With our project we do not strive to be 


### 1. Focus on your Business Models!

Most ORM and ActiveRecord implementations are very closely coupled with your database implementation. You are required to build your "business logic" around your MySQL table structure. This hinders your application flexibility and violates SRP. 

Classical "correct" solution is to create methods for all the operations that store your model data in the database yourself. With this approach, even a simple application covers multiple screens of code a lot of which is duplicated.

Agile Data solves this problem through **full separation** between your [Domain Model](https://github.com/atk4/dataset/wiki/Business-Models) and [Persistence](https://github.com/atk4/dataset/wiki/Persistence). It does this in a practical way too, where you have to write very little code.

As a result, your models will look beautiful and well-organised, can take full advantage of inheritance and composition patterns, yet remain fully detached from your database:

 - Performing changes in database, such as renaming table, field or even normalizing table will not force you to restructure your code.
 - You can easily cerate Unit Test for your models.
 - Your business logic remains clean, consise and very well organised.
 - Use same model with SQL and NoSQL. 
 - Many extensions (Join, SoftDelete, Audit, Validation, SQL Expressions, and many more)
  

 in a **practical way**. By practical we mean - you don't have to write load/save queries yourself, but the system will gladly map your fields for you.

**Other frameworks** tend to focus on direct mapping between your database and classes. This hinders your application flexibility (how many lines of code do you have to change if your DBA decides to split table into 2 joined tables).

By focusing developer's attention on implementing Business Models your application will look much better and less "hacky".

### 2. DataSet Concepts

Agile Data organises your Business Models into Sets. For example you can have a set of Users. You can also have another set of OnlineUsers, implemented as a sub-set of "User" model. Some DataSets can be declared as classes, such as `Model_Client extends Model_User` but others can be created on the fly, for instance if you want to see Orders of a currently logged-in user. Agile Data educates developer to work with DataSets to preserve data safety. 

There are several huge advantages in Agile Data implementation of DataSets:

 - you can traverse from one data-set to another: OnlineUsers -> BasketItems.
 - traversing models that are persisted in SQL saves performance by using sub-queries.
 - as you traverse, you can add add more conditions on your DataSets.
 - you can traverse between models that use different persistence drivers -> MySQL -> MongoDB

DataSet concept significantly improves data integrity, security and scalability. 

### 3. No more RAW queries

If you wish to optimise your SQL queries, often ORM will limit you and even Query Builder will make your life hard. With Agile Data not only you can build any reasonable qurey, but you can integrate integrate it with native 



 - Query Builder, Relations and Active Record that work in **great synergy**.
 - Any Query policy. You will **no longer** have excuse to **write raw queries**.
 - Use power of **SQL** with PDO-databases, while also being compatible with **NoSQL** databases.

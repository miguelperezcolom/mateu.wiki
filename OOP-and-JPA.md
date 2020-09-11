Here follow some words about Object Oriented Programming (OOP) which I think that could be useful for someone.

## Classic development

In a classic databse based development you would create a database schema to reflect your data model.

You would create the primary and foreign keys, and other constraints as needed.

You would also create triggers that react to data changes, and create stored procedures to hold your logic and to get data graphs out of the database.

You would also shard your database when you need to horizontally scale.

On top of all this, you would create a UI layer to access your database.

This approach is a very much good one and I have used it for many years. It is rock solid and very much clear.

Anyway, there is a quite better approach with java.

## OOP

With JPA you can move the weight of your application from your database to the java layer.

You basically work with objects which can be persisted.

This approach has several benefits.

With java you can use OOP so you can benefit from inheritance and polymorphism.

Your logic can be spread among your classes in a natural distribution, so you (should) find the code where you think it should be. 

Java is also a better language than PLSQL, and the Java ecosystem is extremely richer.  

Also, the wonderful java IDEs and tools help.

If you need to develop a complicated logic, you will absolutely prefer to do it with java than with PLSQL.

So, developing in Java is very much more productive than programming in PLSQL.

Also performance is superior in java and, when you need to scale your app, it is easier to achieve it with java than with the database.

Here comes an equivalence table:

| Database  | Java  |
|---|---|
| Transactions  | Transactions  |
| Tables | Entities (you should change your chip, though) |
| Relations  | Collections and references  |
| Constraints  | Bean validation api and JPA annotations |
| Triggers | Override setters, entity listeners and callbacks |
| SQL | JPQL and native SQL |
| Stored procedures | Class methods |


Please notice that there are some limitations on JPA callbacks (you can not update other entities, and you basically end by firing events for that purpose), which embrace you to use eventual consistency in your model. It's not bad, but it is something you must be aware of.



***

Continue with the manual at [good practices](Good-practices).






 
  
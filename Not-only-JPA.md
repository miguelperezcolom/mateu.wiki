In fact you can also create a Mateu-MDD application without JPA.

## Create an application from the database schema

The same way that Mateu-MDD infers the views and components from our JPA entities by using java reflection we can do it by looking at our database schema.

Please note that I am talking for both relational and nosql databases. 

So, Mateu-MDD is able to look at your database schema and create a complete CRUD for your database tables.

To extend the database schema with additional metadata to refine the way Mateu-MDD infers the views you can create and fill special tables. There you will put this additional info and Mateu-MDD will get it.

The solution is less powerful than using JPA, but for simple scenarios it can do the work.


## Create an application from server side java classes

Imagine you want to create a simple application from some java classes which will run inside a servlet container like Tomcat or Jetty.

You could just need an application to publish some methods inside your server side classes.

You can also do it with Mateu-MDD.

This is something which can also be done with JPA.


## PMOs

Explicar lo que es un PMO y como utilizarlos con Mateu-MDD

# Only JPA at the moment

At this stage only JPA is supported.

I will work on the other options as soon as I have time ;)
 

> Pensar si lo estructuramos diferente, dando el mismo peso a las 3 posibilidades: JPA, esquema de base de datos y clases java sin JPA




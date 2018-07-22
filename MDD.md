Mateu MDD is a lightweight Model Driven Development, aka MDD.

So, you define your data model using annotated java classes (tipically JPA entities, though not only) and Mateu-MDD inspects them to create on the fly a responsive web application to maintain your data.


![MDD](https://github.com/miguelperezcolom/mateu-mdd/blob/master/doc/images/mdd01.png?raw=true)


It's not only about writing code fast, but the resultant code is bullet proof. There are no mistakes and the app works as expected. My experience is that maintenances done with MDD never fail and I live very much more calm. 

As the written code is the minimum, there do not exist places to do coding mistakes ;)


Anyway, a real application is not only about maintaining entities with CRUDs, but you need to add custom views. 

With Mateu MDD you can do it.

## Workflow

These are the common choices for exposing you model entities, from the easiest one to the finest grained one. 

### Expose your JPA entities with CRUDs

This is the simplest and most common action.

You just need to add a menu option to open a complete CRUD for your JPA entities.

```java

m.add(new MDDAction("Customers", Customer.class));

```
This line of code will add a menu option to your menu so the user can open a CRUD for:

- listing your customers
- add new customers
- delete existing customers
- and call any business logic inside any of your Customer class methods you expose simply by annotating them with the @Action annotation.  


### Annotate your JPA entities



### Create CRUDs from custom queries

### Create PMOs

### Create custom Vaadin components
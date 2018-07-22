Mateu MDD is a lightweight Model Driven Development, aka MDD.

So, you define your data model using annotated java classes (tipically JPA entities, though not only) and Mateu-MDD inspects them to create on the fly a responsive web application to maintain your data.


![MDD](https://github.com/miguelperezcolom/mateu-mdd/blob/master/doc/images/mdd01.png?raw=true)


It's not only about writing code fast, but the resultant code is bullet proof. There are no mistakes and the app works as expected. My experience is that maintenances done with MDD never fail and I live very much more calm. 

As the written code is the minimum, there do not exist places to do coding mistakes ;)


Anyway, a real application is not only about maintaining entities with CRUDs, but you need to add custom views. 

With Mateu MDD you can do it.

## Workflow

This is the common choices for exposing you model entities, from the easiest one to the finest grained one. 

### Expose your JPA entities with CRUDs

### Annotate your JPA entities

### Create CRUDs from custom queries

### Create PMOs

### Create custom Vaadin components
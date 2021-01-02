Mateu migration to Vaadin Flow has already started. Besides migrating to Vaadin Flow, I am using this migration to remove a lot of old code and to add some features to Mateu.

## New features 

These are some of the new features which are being added to Mateu:

### New way to create cruds

Besides the old way, you will now be able to create cruds in a clearer way:

```java
   
    @Menuoption
    Class persons = Person.class; // Old way

    @Menuoption
    Crud<Company> companies; // New way

```

### Create cruds from JPQL

We should be able to infer the whole crud (columns, filters and target entity) from a simple JPQL sentence:

```java
   
    @Menuoption
    @Crud
    String persons = "select x.id, x.name, x.age from Person x where x.name = :name";

```

### Nested forms

We will be able to create forms inside forms:

```java
   
public class MyForm {

    // form fields

    String persons = "select x.id, x.name, x.age from Person x where x.name = :name";
}

```

### Custom layout
### Semantic components  


## Conclusion

With this migration I hope it will be easier to add custom components to you apps. 
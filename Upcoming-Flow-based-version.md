Mateu migration to Vaadin Flow has already started. Besides migrating to Vaadin Flow, I am using this migration to remove a lot of old code and to add some features to Mateu.

## New features 

These are some of the new features which are being added to Mateu.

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

    // nested form, with its own actions
    @NestedForm
    SubForm subform;

    // more form fields and actions
}

```

### For target

I will add a parameter to the @Action annotation so we will be able to state the form target (e.g. replace form, show message at the top, show message at the bottom, show message below button, ...) 

### More layouts

We will be able to state different layouts for our applications (e.g. with the menu at the left side), and even create our custom layouts:

```java

@MateuUI(layout = LeftSideMenuLayout.class)
public class MyApp {

}

```

### Semantic components  

I will create a set of components which we will be able to use inside our UIs (e.g. a hero, a footer, cards, ...).

## Conclusion

With this migration I hope it will be easier to add custom components to you apps. 
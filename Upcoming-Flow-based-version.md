Mateu migration to Vaadin Flow has already started. This should allow us to use the latest version of Vaadin when building our UIs using Mateu.

Besides migrating to Vaadin Flow, I am using this migration to remove a lot of old code and to add some features to Mateu. The project has evolved a lot during these years, and there was a lot of old code which needed some refactoring. Also, there were some pending features which aroused while using Mateu to build real world enterprise apps and which I want to add in this new version of Mateu.

I have also revisited a lot of decisions I made when I started the project. This revision has taken a lot of time, but it's part of my workflow to periodically rethink things and check if I would better do things in a different way. 

This migration will not affect your existing applications unless you are using your own custom vaadin components.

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

## New repo builder

You will be able to create UI components from your model like with repos in Spring boot data, in order to use them inside your existing Vaadin UI:

```java

@MateuBuilder
public interface MyBuilder {

    CrudComponent<Person> getCrudForPerson();

    @Filters("id,name,age")
    @Columns("name[width=200px],birthDate as 'Born',registered")
    @Fileds("name*,age,birthDate,registered")
    CrudComponent<Person> getAnotherCrudForPerson();

    FormComponent<Person> getFormForPerson();

    FormComponent<Person> getEditorForPerson(Supplier<Person> loader, Consumer<Person> save);

    FormComponent<Person> getFormForPerson(Consumer<Person> save, Consumer<Person> process);

    @Jpql("select p.name from Person p")
    CrudComponent<Person> getCrudForPersonFromJpqlAnnotation();

    CrudComponent<Person> getCrudForPersonFromJpql(String jpql);

    CustomizedCrudComponent<PersonSearchForm, PersonRow, PersonEditorForm, PersonService> 
        getCustomizedCrudForPerson();

    CustomizedCrudComponent<PersonSearchForm, PersonRow, PersonEditorForm> 
        getOtherCustomizedCrudForPerson(Service<PersonSearchForm, PersonRow, PersonEditorForm> service);
}

```

### List view options

For the list view of cruds you will be able to switch among detailed list, cards and master-detail layouts.

### Save crud filters

You will be able to save and restore filters used in cruds. Filters will be available for global and user scope.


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

### Form target

I will add a parameter to the @Action annotation so we will be able to state the form target (e.g. replace form, show message at the top, show message at the bottom, show message below button, ...) 

### More layouts

We will be able to state different layouts for our applications (e.g. with the menu at the left side), and even create our custom layouts:

```java

@MateuUI(layout = LeftSideMenuLayout.class)
public class MyApp {

}

```

### Semantic components  

I will create a set of semantic components (UX) which we will be able to use inside our UIs (e.g. a hero, a footer, cards, ...).

## Conclusion

With this new version of Mateu you will indeed be using the latest version of Vaadin, which is obviously a good thing (it sounds strange to build your app on top of a deprecated, though good, library). Also, you will be able to build your own webcomponents and use them from your application. 

With the new features you will need even less lines of code to write your UIs, so it seems a good step forward.

The main technical issues have already been solved, so only plain work is left. Anyway, it will surely take some months before the new version sees the light.

## Documents and materials

- [Analysis doc](https://docs.google.com/document/d/1lHoGS80YvNJsLp3ij8bDvJgB7qVqvVlmtE2uc14j9mc/edit?usp=sharing)
- [Design doc (WIP)](https://docs.google.com/document/d/18E2gnV_sVw9yB7gOUgZYSXVqx2gCq2gCkLiC7vss35k/edit?usp=sharing)

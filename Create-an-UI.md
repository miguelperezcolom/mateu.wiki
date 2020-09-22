As we pointed out in the previous chapter, for creating a mateu-mdd application you basically have 2 tasks:

1. create a model
1. create an UI

This chapter focuses on the second point.


## The simplest case

Your application can be just a class with methods that you want to expose.

If this is your case, you could simply extend the `MateuUI` class and annotate the fields and methods you want to publish.

This is an example:

```java

@MateuMDDUI(path = "")
public class MySimpleApp extends MateuUI {

    @Home
    String msg = "Hello world!";

}

```

If you want to let you users maintain any of your JPA entities you can tell Mateu MDD to expose a CRUD as follows:

```java

@MateuMDDUI(path = "")
public class MySimpleApp extends MateuUI {

    @Action
    Class customers = Customer.class;

}
```

And, if you want to protect your app, just annotate it with `@Private`:

```java

@MateuMDDUI(path = "")
@Private
public class MySimpleApp extends MateuUI {

    ....

}
```

More about authentication and authorization at [Authentication](https://github.com/miguelperezcolom/mateu-mdd/wiki/Authentication).

## Add submenus

You can add submenus easily by creating a class with @Action annotated methods:

```java

public class MySubMenu {

    @Action
    String option1 = "Returned from option 1";


    @Action
    String option2() {
        return "Returned from option 2";
    }

}


```

And then use it from your application class:

```java

@MateuMDDUI(path = "")
public class MySimpleApp extends MateuUI {

    ...

    @Submenu
    MySubmenu aSubMenu;

    ...

}

```


You can do a lot more things with Mateu MDD, but here we are just opening your appetite ;)

It your application structure is more complex with a lot of submenus and things like this, please keep reading...


## Divide your UI in areas

If your application is huge with a lot of menu options you would like to divide it in functional areas, each one with its own menu.

The way to declare areas is like creating submenus. Just create a field in your UI and annotate it with the `@Area`annotation:

```java

@MateuMDDUI(path = "")
public class MySimpleApp extends MateuUI {

    ...

    @Area
    ConfigArea configuration;

    @Area
    SalesArea sales;

    @Area
    FinancialArea financials;

    ...

}

```

For each area, you would create a class with its own menu options:

```java

public class FinancialArea {

    ...

    @Submenu
    InvoicesSubmenu payments;

    @Submenu
    PaymentsSubmenu payments;

    ...

}

```

***

Continue with the manual at [views](Views).
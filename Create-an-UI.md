As we pointed out in the previous chapter, for creating a mateu-mdd application you basically have 2 tasks:

1. create a model
1. create an UI

This chapter focuses on the second point.


## The simplest case

Your application can be just a class with methods that you want to expose.

If this is your case, you could simply extend the `SimpleMDDApplication` class and annotate the methods you want to publish.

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

And, if you want to protect your app, just overwrite the `isAuthenticationNeeded` method:

```java

@MateuMDDUI(path = "")
public class MySimpleApp extends MateuUI {

    @Override
    public boolean isAuthenticationNeeded() {
        return true;
    }

}
```


## Add submenus

You can add submenus easily by creating a class with @Action annotated methods:

```java

public class SubMenu {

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

    @SubApp
    SubMenu aSubMenu = new SubMenu();

    ...

}

```


You can do a lot more things with Mateu MDD, but here we are just opening your appetite ;)

It your application structure is more complex and you need submenus and things like this, please keep reading...


## Divide your UI in areas

TODO: acabar


***

Continue with the manual at [views](Views).
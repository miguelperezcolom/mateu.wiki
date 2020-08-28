As we pointed out in the previous chapter, for creating a mateu-mdd application you basically have 2 tasks:

1. create a model
1. define your app structure and menus

This chapter focuses on the second point.


## The simplest case

Your application can be just a class with methods that you want to expose.

If this is your case, you could simply extend the `SimpleMDDApplication` class and annotate the methods you want to publish.

This is an example:

```java

@MateuMDDApp(path = "")
public class MySimpleApp extends SimpleMDDApplication {

    @Action(order = 10)
    public String sayHello(String name) {
        return "Hello " + name + "!";
    }


}

```

If you want to let you users maintain any of your JPA entities you can tell Mateu MDD to expose a CRUD as follows:

```java

@MateuMDDApp(path = "")
public class MySimpleApp extends SimpleMDDApplication {

    @Action(name = "Customers", order = 10)
    public Class openCrud() {
        return Customer.class;
    }

}
```

And, if you want to protect your app, just overwrite the `isAuthenticationNeeded` method:

```java

@MateuMDDApp(path = "")
public class MySimpleApp extends SimpleMDDApplication {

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

    @Action(order = 10)
    public String option1() {
        return "Returned from option 1";
    }


    @Action(order = 20)
    public String option2() {
        return "Returned from option 2";
    }

}


```

And then use it from your application class:

```java

@MateuMDDApp(path = "")
public class SimpleApp extends SimpleMDDApplication {

    ...

    @SubApp(order = 3)
    public SubMenu aSubMenu() {
        return new SubMenu();
    }

    ...

}

```


You can do a lot more things with Mateu MDD, but here we are just opening your appetite ;)

It your application structure is more complex and you need submenus and things like this, please keep reading...

### TODO

Pensar un modo "sencillo" de añadir áreas, módulos y composición de aplicaciones.

## App structure

An application can be quite huge, with lots of menus and submenus.

To deal with little and big applications we have created a clear application structure.

- Application
  - Areas
    - Modules
      - Menus

So, your application will extend `BaseMDDApplication` and you will have to provide the areas, modules and menus which define your application, mainly by extending the provided abstract classes set.

Please note that these parts of your application are shareable among projects and that by defining you application in such a way you can benefit of java inheritance, polymorfirsm, etc to build your apps. 

You can for example spread your application in separate projects so each area or module resides in one different project, and then just add the dependency to that project to use it in your application.

You can also extend an existing application, area, module or menu to add new options or to hide existing ones, or just to change the order they appear.
  
It's the base for application extension and composition.

It's wonderful, believe me ;)

### Areas

By extending BaseMDDApplication you will have to implement the `buildAreas()` method.

```java

public class MyApp extends BaseMDDApp {

    public String getName() {
        return "My Appp";
    }

    public List<AbstractArea> buildAreas() {
        return Arrays.asList(new MainArea(), new UseCasesArea(), 
                                                new PrivateArea());
    }

}

```

As you can see above, you will return a list of the Areas of your application.

An area is a big piece of your application (e.g. admin, financial, operations, booking, ...).

Your users will always be in 1 only area while working with your app, and they will only see the options available in that current area.

If they want to do something which is in another area of your application, they will have to switch to that area to see the menus and choose the option.

In fact, there is a search in menu options list so they can directly call a menu option from there, but the idea is the user to only see the options for the area he is working at.

If your app has 1 only area, all this behaviour is hidden.


Here you have a simple area example:

```java

public class MainArea extends AbstractArea {
    
    public MainArea() {
        super("Main area");
        defaultAction = new MDDOpenCRUDAction("Welcome page", 
                BasicFieldsDemoEntity.class);
    }

    @Override
    public List<AbstractModule> buildModules() {
        return Arrays.asList(new DeepMenusModule(), new MainModule());
    }

    @Override
    public boolean isPublicAccess() {
        return true;
    }

}

```

### Modules

For each area you will extend the AbstractArea class and so you will have to implement the `buildModules()` method.

```java
    @Override
    public List<AbstractModule> buildModules() {
        return Arrays.asList(new DeepMenusModule(), new MainModule());
    }
```

The `AbstractArea.buildModules()` method return a list of AbstractModule objects.

A module holds a group of menu options, and we mainly use it for organising our application menu.

A typical module looks like this:

```java

public class UseCasesModule extends AbstractModule {
    @Override
    public String getName() {
        return "Use cases";
    }

    @Override
    public List<MenuEntry> buildMenu() {
        List<MenuEntry> l = new ArrayList<>();

        l.add(new MDDOpenCRUDAction("Accounts", BankAccount.class));

        l.add(new MDDOpenCRUDAction("Payments", Payment.class));
        

        ... add more menus and submenus


        return l;
    }
}

```

### Menu options

This is the last element of our application structure.

We use it to open CRUD maintenances for our model data, or to call methods of classes at the server side.
 
We can create any number of levels, with submenus and leaf menu options.

Here you have an example:

```java

    // l is a list of MenuEntry, when building the menu of a module 
    // or inside another menu

    l.add(new AbstractMenu("Bank account") {

        @Override
        public List<MenuEntry> buildEntries() {
            List<MenuEntry> l = new ArrayList<>();

            l.add(new MDDOpenCRUDAction("Accounts", BankAccount.class));

            l.add(new MDDOpenCRUDAction("Payments", Payment.class));

            return l;
        }

     });

       

```




***

Continue with the manual at [views](Views).
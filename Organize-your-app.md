To create a mateu-mdd application you basically have 2 tasks:

- create a model
- define your app structure and menus

Remember you can create the model using JPA or POJOS.

This chapter focuses on the second point.


## The simplest case

Your application can be just a class with methods that you want to expose.

If this is your case, you could simply extend the `SimpleMDDApp` class and annotate the methods you want to publish.

This is an example:

```java

public class MySimpleApp extends SimpleMDDApplication {

    @Action
    public String sayHello(String name) {
        return "Hello " + name + "!";
    }


}

```

Here you see how to open a CRUD for your entities:

```java

    @Action("Customers")
    public AbstractAction openCrud() {
        return new MDDOpenCRUDAction(Customer.class);
    }

```

And, if you want to protect your app, just extend the `isAuthenticationNeeded` method:

```java

    @Override
    public boolean isAuthenticationNeeded() {
        return true;
    }

```


It your application structure is more complex and you need submenus and things like this, please keep reading...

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
        return Arrays.asList(new MainArea(), new UseCasesArea(), new PrivateArea());
    }

}

```

As you can see above, you will return a list of the Areas of your application.

An area is a big piece of your application (e.g. admin, financial, operations, booking, ...).

You users will always be in 1 only area while working with your app, and will only see the options available in their current area.

If they want to do something which is in another area of your application, they will have to switch to that area to see the menus ad choose the option.

In fact, there is a search in menus option so he can directly call that menu option, but the idea is that the user will only see at each moment the options for the area he is working at.

If your app has only 1 area, all this behaviour is hidden.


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



        l.add(new AbstractMenu("Bank account") {
            @Override
            public List<MenuEntry> buildEntries() {
                List<MenuEntry> l = new ArrayList<>();

                l.add(new MDDOpenCRUDAction("Accounts", BankAccount.class));

                l.add(new MDDOpenCRUDAction("Payments", Payment.class));

                return l;
            }
        });




        l.add(new AbstractMenu("Invoicing") {
            @Override
            public List<MenuEntry> buildEntries() {
                List<MenuEntry> l = new ArrayList<>();


                l.add(new MDDOpenCRUDAction("Customers", Customer.class));

                l.add(new MDDOpenCRUDAction("Invoices", Invoice.class));

                return l;
            }
        });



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

public class UseCasesModule extends AbstractModule {
    @Override
    public String getName() {
        return "Use cases";
    }

    @Override
    public List<MenuEntry> buildMenu() {
        List<MenuEntry> l = new ArrayList<>();

        l.add(new AbstractMenu("Bank account") {
            @Override
            public List<MenuEntry> buildEntries() {
                List<MenuEntry> l = new ArrayList<>();

                l.add(new MDDOpenCRUDAction("Accounts", BankAccount.class));

                l.add(new MDDOpenCRUDAction("Payments", Payment.class));

                return l;
            }
        });

        return l;
    }
}

```



As we pointed out in the previous chapter, for creating a mateu-mdd application you basically have 2 tasks:

1. create a model
1. create an UI

This chapter focuses on the second point.


## The basic usage

Building an UI with Mateu is so easy as creating a class and adding some annotations. 

Your ui can be a simple form or it can be a full application with menus, and submenus. If you only want to create a form please visit [Forms](Forms). If you want to create an app with menus, home, etc please keep reading.

Creating an UI with Mateu is so easy as this:

```java

@MateuUI(path = "")
public class MySimpleApp {

    @Home
    String msg = "Hello world!";

}

```

It would result in something like this:

<p align="center"><img src="https://github.com/miguelperezcolom/mateu-mdd/blob/master/doc/images/ui01.png?raw=true" width="600"/></p>


And remember it's fully responsive:

<p align="center"><table align="center" border=0 width=600>
<tr><td><img src="https://github.com/miguelperezcolom/mateu-mdd/blob/master/doc/images/mobile01.png?raw=true" width="300"/></td><td></td><td><img src="https://github.com/miguelperezcolom/mateu-mdd/blob/master/doc/images/mobile02.png?raw=true" width="300"/></td></tr>
<tr><td align="center">As seen on mobile</td><td></td><td align="center">Menu opened on mobile</td></tr></table></p>



If you want to let you users maintain any of your JPA entities you can tell Mateu MDD to expose a CRUD as follows:

```java

@MateuUI(path = "")
public class MySimpleApp {

    @MenuOption
    Class customers = Customer.class;

}
```

And, if you want to protect your app, just annotate it with `@Private`:

```java

@MateuUI(path = "")
@Private
public class MySimpleApp {

    ....

}
```

More about authentication and authorization at [Auth](https://github.com/miguelperezcolom/mateu-mdd/wiki/Auth).

Please note that you can publish as many UIs as you want as far as you provide different urls in the `path` attribute of the `@MateuUI` annotation. E.g.:
 
```java

@MateuUI(path = "")
public class MySimpleApp { }

@MateuUI(path = "/invoices")
public class InvoicesApp { }


@MateuUI(path = "/sales")
public class SalesApp { }


```

## Add submenus

You can add submenus easily by creating a class with @MenuOption annotated methods:

```java

public class MySubMenu {

    @MenuOption
    String option1 = "Returned from option 1";


    @MenuOption
    String option2() {
        return "Returned from option 2";
    }

}


```

And then use it from your UI class:

```java

@MateuUI(path = "")
public class MySimpleApp {

    ...

    @Submenu
    MySubmenu aSubMenu;

    ...

}

```

The typical aspect of the menu bar is like this, showing the app name and the menu options:

<p align="center"><img src="https://github.com/miguelperezcolom/mateu-mdd/blob/master/doc/images/header_simple.png?raw=true" width="973"/></p>



You can do a lot more things with Mateu MDD, but here we are just opening your appetite ;)

It your application structure is more complex with a lot of submenus and things like this, please keep reading...


## Divide your UI in areas

If your application is huge with a lot of menu options you would like to divide it in functional areas, each one with its own menu.

The way to declare areas is like creating submenus. Just create a field in your UI and annotate it with the `@Area`annotation:

```java

@MateuUI(path = "")
public class MySimpleApp {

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

This is the typical header with areas, which shows the current area and its menus:

<p align="center"><img src="https://github.com/miguelperezcolom/mateu-mdd/blob/master/doc/images/header_complex.png?raw=true" width="971"/></p>

And this is what happens when you clic on the area icon or area name, so a window pop ups to let us choose which area we want to change to:

<p align="center"><img src="https://github.com/miguelperezcolom/mateu-mdd/blob/master/doc/images/changeareav2.png?raw=true" width="1021"/></p>


## UI components

Your UI menu options can be use by the user to open a [crud view](Views) to maintain your entities, a [form](Forms) to trigger some logic, or get some data (perhaps in the form of a file to be downloaded). We can also use them to open any [Vaadin component](Custom-Vaadin-components) so, in fact, there is no limit in what we can show to the user.

## Read request parameters

If you want to read the request parameters to instantiate your UI you only have to create a contructor with an HttpServletRequest as parameter:

```java

@MateuUI(path = "")
public class SimpleUI {

    public SimpleUI(HttpServletRequest request) {
        // use request parameters and attributes for UI initialization
    }



}

```


***

Continue with the manual at [views](Views).
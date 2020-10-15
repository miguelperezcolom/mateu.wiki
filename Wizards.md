Some times there are so many parameters in a method call that you want to split them among several steps. Other times, some parameters depend on previous values you have entered for other parameters. For these cases I added support for wizards inside Mateu.

A wizard is just a set of steps the user must follow when filling some values or parameters. We can open wizards either by returning an object implementing the `WizardPage` interface or by declaring a field of a type which implements that interface. E.g.:

```java

@MateuUI(path = "")
public class MySimpleApp {

    @Home
    MyWizardPage1 myWizard;

}

public class MyWizardPage1 implements WizardPage {

    @NotEmpty
    String yourName;

    LocalDate yourBirthDate;

    // ...

}


```


The `WizardPage` interface is quite an easy and straightforward one:

```java

public interface WizardPage {

    WizardPage getPrevious();

    boolean hasNext();

    WizardPage getNext();

    default boolean isValid() {
        return true;
    }

    default void onOk() throws Throwable {
        System.out.println("wizard done");
    }

}

```

The user will navigate through the wizard pages until `hasNext()` returns `false`, when the user will be presented a button to call the last page's `onOk` method. For each step you can query your database to fill the following step, or whatever you need to do. All of the data values entered by the user are available inside your wizard pages at any moment.

And that's all.

This would an example of the **first page** of a wizard:

<p align="center"><img src="https://github.com/miguelperezcolom/mateu-mdd/blob/master/doc/images/wizard01.png?raw=true" width="600"/></p>


And this could the an example of the **last page** of a wizard:

<p align="center"><img src="https://github.com/miguelperezcolom/mateu-mdd/blob/master/doc/images/wizard02.png?raw=true" width="600"/></p>


## Read request parameters

If you want to read the request parameters to instantiate your UI you only have to create a contructor with an HttpServletRequest as parameter:

```java

@MateuUI(path = "/wizard")
@Getter@Setter
public class MyWizardPage1 implements WizardPage {

    public MyWizardPage1(HttpServletRequest request) {
        email = request.getParameter("email");
    }


    String email;



}

```

So you can later do something like this:

`http://localhost:8080/wizard?email=hola`



***

Continue with the manual at [parameter injection](Parameter-injection).

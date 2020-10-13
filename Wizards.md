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


And this couls the an example of the **last page** of a wizard:

<p align="center"><img src="https://github.com/miguelperezcolom/mateu-mdd/blob/master/doc/images/wizard02.png?raw=true" width="600"/></p>


I use them for example to let the users confirm a booking, so 

- the user first tells me when and where he wants to go for holidays
- in the following step I show the list of available hotels and he can choose one of them
- in the following step I show the list of available rooms fo this hotel, so he can choose
- in the following step he fills some data and chooses to confirm the booking

 



***

Continue with the manual at [parameter injection](Parameter-injection).

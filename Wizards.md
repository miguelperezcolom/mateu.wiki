Some times there are so many parameters in a method call that you want to split them among several steps.

Other times, some parameters depend on previous values you have entered for other parameters.

For these cases I added support for wizards inside Mateu MDD.

A wizard is just a set of steps the user must follow when filling some values or parameters.

To create a wizard you must implement the `WizardPage` interface for each of the wizard pages:

```java

package io.mateu.mdd.core.interfaces;

public interface WizardPage {

    WizardPage getPrevious();

    WizardPage getNext();

}

```

The wizard allows also to state some actions for the gathered data.

In Mateu MDD you can use wizards as method parameters, instead of using methods with a lot of parameters.

```java

    @Action("Book hotel")
    public static AbstractAction book(UserData user, 
                              HotelBookingWizardFirstPage wizard) 
                        throws Throwable {

        // gather data from the wizard object and confirm the booking

        return new MDDOpenEditorAction(booking);

    }

```




Remember that your method will be exposed to the user as a view action or as a menu option.

So, when the user wants to call your method where you application logic resides, he will be presented a wizard and he will have to follow all of the steps, filling the parameter values.

For each step you can query your database to fill the following step, or whatever you need to do.

Finally, the user will click `OK` and the method will be called.

All of the data values entered by the user will be available inside your wizard object at your method.


And that's all.

I use them for example to let the users confirm a booking, so 

- the user first tells me when and where he wants to go for holidays
- in the following step I show the list of available hotels and he can choose one of them
- in the following step I show the list of available rooms fo this hotel, so he can choose
- in the following step he fills some data and chooses to confirm the booking

 


Some times there are so many parameters in a method call that you want to split them among several steps.

Other times, some parameters depend on previous values you have entered for other parameters.

For these cases I added support for wizards inside mateu-mdd.

A wizard is just a set of steps the user must follow when filling some values or parameters.

The wizard allows also to state some actions for the gathered data.

In mateu-mdd you can use wizards as method parameters, instead of using methods with a lot of parameters.

```java

    @Action(name = "Book hotel")
    public static MDDLink book(UserData user, HotelBookingWizard wizard) 
                        throws Throwable {

        // gather data from the wizard object and confirm the booking

        return new MDDLink(HotelService.class, ActionType.OPENEDITOR, 
                                 new Data("_id", serviceId));
    }

```

To create a wizard you must extend the AbstractWizard class

```java

package io.mateu.erp.model.booking.hotel;

import io.mateu.ui.mdd.server.BaseServerSideWizard;

public class HotelBookingWizard extends BaseServerSideWizard {

    public HotelBookingWizard() {
        add(new Pagina1());
        add(new Pagina2());
        add(new Pagina2b());
        add(new Pagina3());
    }

}

```

And, for each page /step you must extend the AsbtractWizardPage class

```java

package io.mateu.erp.model.booking.hotel;

import io.mateu.erp.model.world.State;
import io.mateu.erp.model.partners.Actor;
import io.mateu.ui.mdd.server.AbstractServerSideWizardPage;
import io.mateu.ui.mdd.server.annotations.SameLine;
import lombok.Getter;
import lombok.Setter;

import javax.validation.constraints.NotNull;
import java.time.LocalDate;
import java.util.Arrays;
import java.util.List;

@Getter
@Setter
public class Pagina1 extends AbstractServerSideWizardPage {

    @NotNull
    private Actor agency;

    @NotNull
    private State state;

    @NotNull
    private LocalDate checkin = LocalDate.of(2018, 1, 15);

    @SameLine
    @NotNull
    private LocalDate checkout = LocalDate.of(2018, 1, 23);

    @SameLine
    @NotNull
    private LocalDate formalizationDate = LocalDate.now();

    @NotNull
    private List<Occupation> occupations = 
                      Arrays.asList(new Occupation(1, 2, null));

    @Override
    public String getTitle() {
        return "Search filters";
    }
}


```

Remember that your method will be exposed to the user as a view action or as a menu option.

So, when the user wants to call your method where you application logic resides, he will be presented a wizard and he will have to follow all of the steps, filling the parameter values.

For each step you can query your database to fill the following step, or whatever you need to do.

Finally, the user will click `OK` and the method will be called.

All of the data values entered by the user will be available inside your wizard object at your method

```java

    @Action(name = "Look for available")
    public static MDDLink book(UserData user, HotelBookingWizard wizard) 
                                     throws Throwable {
        Pagina2 p2 = (Pagina2)wizard.getPages().get(1);
        Pagina2b p2b = (Pagina2b)wizard.getPages().get(2);
        Pagina3 p3 = (Pagina3)wizard.getPages().get(3);
        long serviceId = createFromKey(user, 
                                new KeyValue(p2b.getOption().getKey()), 
                                p3.getAgencyReference(), 
                                p3.getLeadName(), 
                                p3.getComments());
        return new MDDLink(HotelService.class, ActionType.OPENEDITOR, 
                                 new Data("_id", serviceId));
    }

```

And that's all.

I use them for example to let the users confirm a booking, so 

- the user first tells me when and where he wants to go for holidays
- in the following step I show the list of available hotels and he can choose one of them
- in the following step I show the list of available rooms fo this hotel, so he can choose
- in the following step he fills some data and chooses to confirm the booking

 


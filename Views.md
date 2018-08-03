CRUDs and publishing methods from server side classes will often not be enough.

You always need to create reports or special views for things that go off of the road.

Or perhaps you want to show a different view of an object, beside the default view which is created from the annotated class.

That's why I included views at Mateu mdd.

Currently you can create a list view (a browser with filters) from anything:

- an rpc call
- a jpql query
- a method call

You just need to implement the `RpcView<F, C>`  interface, where F is the filters class and C is the result row class. 

So, you could do something like this:

```java

@Getter@Setter
public class MyRPCListView 
         implements 
             RpcView<MyRPCListView, MyRPCListView.Row> {

    @MainSearchFilter
    private String name;



    @Getter@Setter
    public class Row {
        private String id;
        private String name;
        private String email;
    }

    @Override
    public List<MyRPCListView.Row> rpc(MyRPCListView filters, 
                                             int offset, int limit) {
        // Do the rpc call and return results
    }

    @Override
    public int gatherCount(SampleCustomizedRPCListView filters) {
        // return the number of matching rows
    }
}

```


# Deprecated


Currently there are the following view types available:

- ListView
- View
- CompositeView
- RPCView
- JPQLView


## ListView

The mother of all other views.  

It's an interface you can implement to allow you users to query your database.

Just parameters and the query result

```java

package io.mateu.ui.mdd.server.interfaces;

import io.mateu.ui.core.shared.Data;
import io.mateu.ui.core.shared.UserData;

import javax.persistence.EntityManager;

public interface ListView<T> {

    default String getViewTitle() { return null; };

    default String getParams() {
        return null;
    }

    default String getSums() {
        return null;
    }

    default String getCols() {
        return null;
    }

    default String getColHeaders() {
        return null;
    }

    default String getOrderCriteria() {
        return null;
    }

    default String getAdditionalFilters(EntityManager em, UserData user, 
                                    Data parameters) {
        return null;
    }


    default String buildQuery(EntityManager em, UserData user, 
                                     Data parameters) {
        return null;
    }

}


```

`<T>` is the model class, where the fields and actions are gathered from.

Please note that `<T>` does not need to be a JPA entity class.

By overwriting the list view methods you create a different view of your data.

```java

    @Override
    public String getFields() {
        return "leadname, start, end, confirmed";
    }


```


You can also just make read only or hide some elements of your model class like below

```java

    @Override
    public String getFields() {
        return "-leadName, ¬agency, ¬lines";
    }

    @Override
    public boolean isFieldsListedOnly() {
        return false;
    }

``` 


You would expose your view as follows

```java

  // when crating a menu inside one of your modules

  menu.add(new MDDAction("View 2", View2.class));

```

As any other java class, views can be extended and methods can be overwritten as needed.



## View

You can implement the View interface when you want to show a CRUD which is not the default one.

You can also use them if you do not want to pollute your model class with CRUD related annotations.

Remember you will usually refine your CRUD by using JPA, validation and mateu-mdd annotations which let you control if a field is visible, required or whatever.

The View interface just adds some methods to the ListView interface in order to create new instances of your data class and to know which fields must be presented to the user inside the editor view 

```java

package io.mateu.ui.mdd.server.interfaces;

import io.mateu.ui.core.shared.Data;
import io.mateu.ui.core.shared.UserData;

import javax.persistence.EntityManager;

public interface View<T> extends ListView<T> {

    default String getFields() {
        return null;
    }

    default boolean isFieldsListedOnly() { return true; }

    default T newInstance(EntityManager em, UserData user) {
        return null;
    }

}
```

Here you have an usage example

```java

package io.mateu.mdd.model.tests.view;

import io.mateu.ui.mdd.server.interfaces.View;

public class View2 implements View<Booking> {

    @Override
    public String getFields() {
        return "leadname, start, end, confirmed";
    }

    @Override
    public String getParams() {
        return "leadname";
    }

    @Override
    public String getCols() {
        return "id, leadname, cost, sale";
    }

    @Override
    public String getOrderCriteria() {
        return "confirmed";
    }
}


``` 



## CompositeView

The composite view covers a special case where you want to query on a model class to access a different model class or view.

For example, I want to query the hotels to access and edit the stop sales view.

```java

package io.mateu.mdd.model.rpc;


import io.mateu.ui.mdd.server.interfaces.CompositeView;
import lombok.Getter;
import lombok.Setter;

@Getter@Setter
public class StopSalesListView implements CompositeView<Hotel, StopSalesView> {

    @Override
    public String getViewTitle() {
        return "Stop sales";
    }

    @Override
    public String getParams() {
        return "name";
    }


    @Override
    public String getCols() {
        return "id, name";
    }

    @Override
    public String getColHeaders() {
        return "Hotel name";
    }

    @Override
    public String getActionName() {
        return "Open stop sales";
    }
}


```

And the target view is 

```java

package io.mateu.mdd.model.rpc;

import io.mateu.ui.core.client.views.RPCView;
import io.mateu.ui.core.shared.Data;
import io.mateu.ui.core.shared.GridData;
import io.mateu.ui.core.shared.UserData;
import io.mateu.ui.mdd.server.annotations.Action;
import io.mateu.ui.mdd.server.util.Helper;
import io.mateu.ui.mdd.server.util.JPATransaction;
import lombok.Getter;
import lombok.Setter;

import javax.persistence.EntityManager;
import javax.validation.constraints.NotNull;
import java.time.LocalDate;
import java.time.format.DateTimeFormatter;
import java.util.HashMap;
import java.util.List;
import java.util.Map;

@Getter@Setter
public class StopSalesView implements RPCView<StopSalesMonth, StopSalesLine> {

    @Override
    public String getViewTitle() {
        return "Hotel stop sales";
    }

    @NotNull
    private Hotel hotel;

    private Room room;


    @Override
    public GridData rpc() throws Throwable {

        LocalDate desde = LocalDate.now();
        desde = LocalDate.of(desde.getYear(), desde.getMonthValue(), 1);
        LocalDate hasta = LocalDate.of(desde.getYear(), desde.getMonth(), desde.getDayOfMonth()).plusMonths(1).minusDays(1);

        Map<LocalDate, StopSalesLine> m = new HashMap<>();

        for (StopSalesLine l : getHotel().getStopSalesLines()) 
          if (!l.getEnd().isBefore(desde)) {
            for (LocalDate d = l.getStart(); !d.isAfter(l.getEnd()); 
                     d = d.plusDays(1)) if (!d.isBefore(desde)) {
                m.put(d, l);
                if (d.isAfter(hasta)) hasta = d;
            }
          }


        GridData gd = new GridData();

        int mes = -1;

        DateTimeFormatter f = DateTimeFormatter.ofPattern("yyyy/MM");

        Data data = null;

        for (LocalDate d = desde; !d.isAfter(hasta); d = d.plusDays(1)) {
            if (mes != d.getMonthValue()) {
                gd.getData().add(data = new Data());
                data.set("year", d.getYear());
                data.set("month", d.getMonthValue());
                mes = d.getMonthValue();
            }
            Data dx = new Data();
            dx.set("_text", "" + d.getDayOfMonth());
            DayClosingStatus s = DayClosingStatus.OPEN;
            StopSalesLine l = m.get(d);
            if (l != null) {
                s = DayClosingStatus.CLOSED;
                if (l.getRooms().size() > 0) s = DayClosingStatus.PARTIAL;
                dx.set("_id", l.getId());
            }
            String css = "o-open";
            if (DayClosingStatus.CLOSED.equals(s)) css = "o-closed";
            if (DayClosingStatus.PARTIAL.equals(s)) css = "o-partial";
            dx.set("_css", css);
            data.set("day_" + d.getDayOfMonth(), dx);
        }

        gd.setOffset(0);
        gd.setTotalLength(gd.getData().size());

        return gd;
    }



    @Action(name = "Enter stop sales")
    public void add(UserData user, StopSalesAction action, 
                    LocalDate start, LocalDate end,
                    List<Room> rooms) throws Throwable {

        Helper.transact(new JPATransaction() {
            @Override
            public void run(EntityManager em) throws Throwable {


                StopSalesLine l;
                getHotel().getStopSalesLines().add(l = new StopSalesLine());
                em.persist(l);
                l.setStart(start);
                l.setEnd(end);
                l.setHotel(getHotel());
                l.setOnNormalInventory(true);
                l.setOnSecurityInventory(true);
                l.getRooms().addAll(rooms);

                System.out.println("add()");

            }
        });


    }



}


```
 
Yes, I know it's quite hard.

I will prepare one more simple example, as soon as I review the manual.

I promise for snoopy ;)

## RPCView

The RPCView allows you to give your user the chance query anything from the server side.

Anything you state, obviously ;)

It's a very much simple interface

```java

package io.mateu.ui.mdd.server.interfaces;

import io.mateu.ui.core.shared.GridData;
import io.mateu.ui.core.shared.UserData;

import javax.persistence.EntityManager;

public interface RpcView<T, S> {

    GridData<S> rpc(EntityManager em, UserData user, T parameters);

}

```

Please note that `<T, S>` define the columns of the query results and the editor fields.

The query parameters are extracted from your RPCView implementation fields. 

We have seen an example of RPCView before for the StopSalesView.

## JPQLView

This is an special case of RPCView.

Here you only have to implement the buildQuery method.

```java

package io.mateu.ui.mdd.server;

import io.mateu.ui.core.shared.GridData;
import io.mateu.ui.core.shared.UserData;
import io.mateu.ui.mdd.server.interfaces.RpcView;

import javax.persistence.EntityManager;
import javax.persistence.Query;

public abstract class AbstractJPQLView<S, T> implements RpcView<S, T> {

    public abstract Query buildQuery(EntityManager em, UserData user, S parameters);

    // ...
}

```


CRUDs and publishing methods from server side classes will often not be enough.

You always need to create reports or special views for things that go off of the road.

Or perhaps you want to show a different view of an object, beside the default view which is created from the annotated class.

That's why I included views at mateu-mdd.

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

<T> is the model class, where the fields and actions are gathered from.

Please note that <T> does not need to be a JPA entity class.

By overwriting the list view methods you create a different view of your data.

```java

    @Override
    public String getFields() {
        return "leadname, start, end, confirmed";
    }


```


You can also just hide some elements of your model class like below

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

The composite view covers a special case where you want to query on a model class to access a different model class.

For example, I want to query the hotels to access and edit the stop sales model class.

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

## RPCView

## JPQLView




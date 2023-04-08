One of the most typical features of any enterprise application is to show crud views to maintain our entities. This means a list view to list our entities, usually applying some filters, and the ability to create new entities, modify and delete them.

Creating a crud in Mateu is so easy as declaring a Class field with the entity class as value and annotate it with `@MenuOption`:

```java
package com.example.demo;

import io.mateu.mdd.core.interfaces.Crud;
import io.mateu.mdd.shared.annotations.MateuUI;
import io.mateu.mdd.shared.interfaces.SortCriteria;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.context.annotation.Scope;
import org.springframework.stereotype.Service;

import java.util.List;

@MateuUI("/crud")
@Service @Scope("prototype")
public class SimpleCrud implements Crud<SearchForm, Row> {

    @Autowired
    SimpleCrudService service;

    @Override
    public List<Row> fetchRows(SearchForm filters, List<SortCriteria> sortOrders,
                               int offset, int limit) throws Throwable {
        return service.fetchRows(filters, sortOrders, offset, limit);
    }

    @Override
    public int fetchCount(SearchForm filters) throws Throwable {
        return service.fetchCount(filters);
    }

}
```

That single line of code will result in a list view like this:

<p align="center"><img src="https://github.com/miguelperezcolom/mateu-mdd/blob/master/doc/images/crud.png?raw=true" width="700"/></p>

And, when we clic on a row, in an editor like this:

<p align="center"><img src="https://github.com/miguelperezcolom/mateu-mdd/blob/master/doc/images/crud02.png?raw=true" width="700"/></p>


Mateu uses java reflection to infer the filters, columns and list related actions which will be shown to the user. Mateu will also use java reflection to infer the form fields and form related actions which will be shown when the user wants to create or edit an entity. You can use [annotate](Supported-annotations-list) your entity class if you want to slightly override the default behavior of Mateu.

You can also use some annotations in your menu option declaration to change the default behavior of Mateu:

```java

@MateuUI(path = "")
public class SimpleUI {

    @MenuOption
    @FilterFields("name")
    @Columns("id,name,age")
    @EditableFileds("name,age")
    Class persons = Person.class;

}

```

Anyway automatic CRUDs will often not be enough. You always need to create reports or special views for things that go off of the road. Or perhaps you want to show a different view of an object, beside the default view which is created from the annotated class.

That's why I included views at Mateu. Currently you can create a list view (a browser with filters) from anything:

- an rpc call
- a jpql query
- a method call

## List anything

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

And then publish it like this:

```java

@MateuUI(path = "")
public class SimpleUI {

    @MenuOption
    MyRPCListView myList;

}

```

## CRUD anything

If you want to use the list view as a mean to access and edit records, you should implement the `RpcCrudView<F, C, T>` instead of the `RpcView<F, C>` interface, where the added `T` is the target POJO or entity type. 

## JPQL views

While the rpc views are absolutely generic interfaces, there are some useful JPA oriented base abstract classes:

- `AbstractJPQLListView<R>`
- `AbstractJPQLCrudView<R, T>`

Just feel free to use them if you want to create a list view from a JPQL query result, as in the following code:

```java

@Getter@Setter
public class SampleJPQLLIstView 
         extends AbstractJPQLListView<SampleJPQLLIstView.Row> {

    private String filter;

    @Getter@Setter
    public class Row {
        private String name;
        private int age;
    }


    @Override
    public Query buildQuery(EntityManager em, boolean forCount) {

        String ql = "select ";
        if (forCount) {
            ql += " count(x) ";
        } else {
            ql += " x.stringField, x.intField ";
        }
        ql += " from " + BasicFieldsDemoEntity.class.getName() + " x ";


        Map<String, Object> params = new HashMap<>();

        if (!Strings.isNullOrEmpty(filter)) {
            ql += " where lower(x.stringField) like :p0 ";
            params.put("p0", "%" + filter.toLowerCase() + "%");
        }

        if (!forCount) {
            ql += " order by x.id ";
        }


        Query q = em.createQuery(ql);

        params.keySet().forEach(k -> q.setParameter(k, params.get(k)));

        return q;
    }

}

```

## Let's make it interactive

At this point we know how to search and list things using list views.

Now we want to open things when we double click on our list view rows.

To achive this we only need to override the **isEditHandled** and **onEdit** methods of our list view:


````java

@Getter@Setter
public class RoomingListView extends AbstractJPQLListView<RoomingListView.Row> {

    private LocalDate from;
    private LocalDate to;


    @Getter@Setter
    public class Row {
        @NotInList
        private long partnerId;
        private String name;
        private long bookings;
    }



    @Override
    public Query buildQuery(EntityManager em, boolean forCount) throws Throwable {
        ...
    }

    @Override
    public boolean isEditHandled() {
        return true;
    }

    @Override
    public Object onEdit(Row row) {
        return new RoomingForm(row);
    }
}

````

When we double click on one of our rooming list view rows a **RoomingForm** (a POJO) editor will be presented to our user.



***

Continue with the manual at [wizards](Wizards).
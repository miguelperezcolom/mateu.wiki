To create a mateu-mdd application you basically have 2 tasks:

- create a model
- define your app structure and menus

Remember you can create the model using JPA, a relational database, a nosql database or POJOS.

This chapter focuses on the first point.

## JPA

In short, JPA is a java specification which states how to persist your java objects (entities) to a database and how to later recover them.

Basically you use one object (an instance of EntityManager) to save and restore objects to and from your database. 

You define which objects are persistible by annotating their class with the @Entity annotation, and you can refine the mapping by annotating your classes fields.

**If you do not want to use JPA please go to [Not only JPA](Not-only-JPA)**

## Create our JPA entities

If you are still here it means that you want to create views to maintain your JPA entities.

From now on you should be familiar to JPA (Java Persistence Api).


So, you must first create your entities. For instance:

```java

package com.example.model;

import javax.validation.constraints.NotNull;
import lombok.Getter;
import lombok.Setter;

import javax.persistence.Entity;
import javax.persistence.Id;

/**
 * holder for currencies
 *
 * Created by miguel on 13/9/16.
 */
@Entity
@Getter@Setter
public class Currency {

    @Id
    @NotNull
    private String isoCode;

    private String iso4217Code;

    @NotNull
    private String name;

    private int decimals;
}

```

So far we have our first model entity.

JPA will create the database table for us. We do not need to do anything else.

## Add the menu option

The only thing left for us is to show a menu option so the user can create, modify or delete currencies.

To do it we must just add the option in our application menu:


```java

package com.example;

import com.example.model.Curency;
import com.google.common.collect.Lists;
import io.mateu.common.BaseMDDApp;
import io.mateu.ui.core.client.app.*;
import io.mateu.ui.mdd.client.MDDAction;

import java.util.List;

public class MyApp extends BaseMDDApp {
    @Override
    public String getName() {
        return "Demo app";
    }

    @Override
    public List<AbstractArea> buildAreas() {
        return Lists.newArrayList(new AbstractArea("Demo area") {
            @Override
            public List<AbstractModule> buildModules() {
                return Lists.newArrayList(new AbstractModule() {
                    

                    @Override
                    public List<MenuEntry> buildMenu() {
                        return Lists.newArrayList(

                           new MDDAction("Currencies", Currency.class)

                        );
                    }

                });
            }
        });
    }
}

```




## Run our app

Now we can run our app by issuing

    mvn jetty:run

And now we show the result when we run Mateu-MDD against our model. First, the list view which is accesible by a link `Currencies` shown in the `Admin` menu:

![](https://github.com/miguelperezcolom/mateu-mdd/blob/master/doc/images/mdd02.png?raw=true)

And now the editor view, which is shown when we click on the link to edit a record:

![](https://github.com/miguelperezcolom/mateu-mdd/blob/master/doc/images/mdd03.png?raw=true)


Quite easy and straightforward, isn't it?

## Non basic fields

Now, let's see what happens when we reference the entity Currency from another entity.

Let's have a look at this other class which references our Currency class in a ManyToOne relationship:

```java

/**
 * holder for customers (e.g. a touroperator, a travel agency, ...)
 *
 * Created by miguel on 13/9/16.
 */
@Entity
@Getter
@Setter
public class Actor {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private long id;

    @Required
    private String name;

    private String businessName;

    private String address;

    @ManyToOne
    private Currency currency;

    private PurchaseOrderSendingMethod ordersSendingMethod;
    
    ...

}


```


The result is quite convenient:

![](https://github.com/miguelperezcolom/mateu-mdd/blob/master/doc/images/mdd04.png?raw=true)


Mateu-MDD has been clever enough to detect that we are referencing a Currency entity and is showing a combo box to let us choose which Currency is the right one.

Perfect. This is exactly what I expect to see.

Note how Mateu-MDD has also inferred a combo box for the PurchaseOrderSendingMethod enumeration:

![](https://github.com/miguelperezcolom/mateu-mdd/blob/master/doc/images/mdd05.png?raw=true)


Everything in Mateu-MDD works in this way. It looks at our java classes using java reflection and infers the right component for each field.

## Refining the presentation

Besides looking at JPA annotations and at field types, Mateu-MDD provides additional annotations so we can modify the default behavior.

With these annotations we can group fields inside a tab panel, we can say which fields are required, and more things.

There is a complete list at the end of this manual.  

## Collection fields

Besides single value fields we can have collection fields. E.g. a List or a Map.

When this happens Mateu-MDD will perform in different ways according to the context.

If a list is annotated with the @ElementCollection annotation Mateu-MDD will infer a textarea and will translate each line inside the text to values inside our list.

E.g.

```java

    @ElementCollection
    private List<String> aliases = new ArrayList<>();

```

Will result in:

![](https://github.com/miguelperezcolom/mateu-mdd/blob/master/doc/images/mdd06.png?raw=true)


If it is a list annotated with the @OneToMany or with the @ManyToMany annotations Mateu-MDD will infer a list builder to let the user choose which element to include in the list.

With this code:

```java

    @OneToMany
    private List<Actor> targets = new ArrayList<>();


```

We will see:

![](https://github.com/miguelperezcolom/mateu-mdd/blob/master/doc/images/mdd07.png?raw=true)


I we annotate the list with the @Table annotation Mateu-MDD will infer a table to show the list contents.

> poner ejemplo


If we annotate our list with the @Owned annotation Mateu-MDD will create a table with the options to add, edit or remove the records.

> poner ejemplo


In both cases (@Table and @Owned) we can filter which columns must be shown and we can state which columns must be totalized.  

> poner ejemplo


## Map

For map containers Mateu-MDD infers a table with the map key as the first column and the map value fields inside the rest of columns.

> poner ejemplo 


If you want Mateu-MDD to ignore a field you just need to annotate it with the @Ignored annotation.

> poner ejemplo


## Exposing methods

Another special and interesting use case is when you want to publish a method so the user can call it.

By annotating a method with the @Action annotation Mateu-MDD will infer a button in the view.

If the method is an static method inside a JPA entity Mateu-MDD will show the button at the list view of the CRUD, while if it is a non-static method Mateu-MDD will shoe the button at the editor view of the CRUD.

For instance

```java

    @Action(name = "Purchase")
    public void checkPurchase(EntityManager em) throws Throwable {
        if (!isAlreadyPurchasedBefore() && isAlreadyPurchased()) {
...

        } else {
            throw new Throwable("Nothing changed. No need to purchase again");
        }
    }

```

Will generate:

![](https://github.com/miguelperezcolom/mateu-mdd/blob/master/doc/images/mdd08.png?raw=true)


Note that if the method throws an exception an error message will be shown to the user.


If the method has parameters Mateu-MDD will show a dialog asking the user to enter the values.

For instance:

```java

    @Action(name = "Send pickup times")
    public static void sendPickupTimes(
              EntityManager em, 
              Data parameters, 
              @Parameter(name = "Email")@Required String toEmail, 
              @Parameter(name = "Msg") String msg
         ) throws Throwable {
        
        ...

    }
```

Will result in:

![](https://github.com/miguelperezcolom/mateu-mdd/blob/master/doc/images/mdd09.png?raw=true)


There are some special parameters that Mateu-MDD treats in an special way:

entitymanager
userdata
List<selection>
Data en estático -> parámetros
Data en no estático -> datos

And there are some return values which are treated in an special way:

Data


## End

So far we have seen how to expose our data model to a UI, we have seen what Mateu-MDD infers in some usual use cases and we have also seen how to publish methods so the user can call our server side logic.

In next chapters we will look at some special cases like views and wizards.

And remember you can have a look at the complete supported annotations list at (Supported annotations list)[Supported-annotations-list].




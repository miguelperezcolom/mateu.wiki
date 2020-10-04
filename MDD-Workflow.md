## Typical Mateu MDD workflow

You would typically have chosen to follow whatever layers architecture for your project, but here I am not going to talk about layers. In this chapter we are going to look at the concrete things you can do with Mateu MDD, but it's up to you if you keep things in isolated layers or not (e.g. by allowing direct expossure of your JPA entities, or by forcing the creation of a persistent POJO for any JPA entity you want to expose).

So, in a layer agnostic way, these are the common choices for exposing you model entities, from the straightest one to most customized one. 

### Create your UI

This is the first step. The only thing you have to do is to create a class and annotate it wit the `@MateuUI` annotation.

```java

...

@MateuUI(path = "")
public class MyUI {

}

```

Please note that you can create so many UIs as you want. Just remember to set a different `path` to each one to avoid collissions.

### Expose your JPA entities with CRUDs

This is the simplest and most common action.

You just need to add a menu option to open a complete CRUD for your JPA entities, tipically by returning a class from any `@Action` annotated application method: 

```java

...

@MateuUI(path = "")
public class MyUI{

    @MenuOption
    Class customers = Customer.class;

}

```

The attribute `customers` above will add a menu option to your menu so the user can open a CRUD for:

- listing your customers
- add new customers
- delete existing customers
- and call any business logic inside any of your Customer class methods you expose simply by annotating them with the @Action annotation.  

It will look something like this:

<p align="center"><img src="https://github.com/miguelperezcolom/mateu-mdd/blob/master/doc/images/customers.png?raw=true" width="600"/></p>


### Annotate your JPA entities

This is the natural following step, if only slight customizations of the CRUD are needed.

Just by annotating your JPA class you can:

- add filters to the list view
- select columns which must appear in the list view
- select kpis which must appear in your list view
- prevent the user from adding or removing entities
- remove fields from the CRUD
- change the default presentation of a field
- expose methods as actions, so the use can trigger method calls 

The full annotations list is available [here](Supported-annotations-list). If it is not enough, or if you do not want to pollute your JPA entity class with UI related stuff, you would consider the following steps.

### Create CRUDs (or lists or reports) from custom queries

If you want to customize the list view of the CRUD, you can:

- extend `AbstractJPQLCrudView`, if you want to customize the JPQL query
- implement the `RpcCrudView` interface, if you do not want to get the list of entities from a JPQL query 

If you do not want a CRUD, but just a list view, you can:

- extend `AbstractJPQLListView` and provide the JPQL query
- implement the `RpcView` interface, if you do not want to get the list elements from a non JPQL query 

All about list views is explained [here](Views). And remember the target entity of our cruds can be a plain POJO instead of a JPA entity.

### Create persistent POJOs

If you do now want to pollute your JPA entities with UI related stuff, you could create plain pojos to expose your JPA entities (**remember you must create setters and getters for your fields**).

You create your plain java class and use it as the target of a CRUD view, like below:

```java

@Getter@Setter
public class SampleJPQLToPPOJOCrudView extends 
                  AbstractJPQLCrudView<SampleJPQLToPPOJOCrudView.Row
                                                , SamplePersistentPOJO> {

    private String filter;

    @Override
    public Object deserializeId(String sid) {
        return Long.parseLong(sid);
    }

    @Getter@Setter
    public class Row {

        @Ignored
        private long id;

        private String name;

        private int age;

        @Override
        public String toString() {
            return "" + id;
        }
    }


    @Override
    public Query buildQuery(EntityManager em, boolean forCount) {

        String ql = "select ";

        if (forCount) {
            ql += " count(x) ";
        } else {
            ql += " x.id, x.stringField, x.intField ";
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

    @Override
    public Class getRowClass() {
        return Row.class;
    }
}

```

And the persistent POJO would be something like this:

```java

@Getter@Setter
public class SamplePPOJO implements PersistentPOJO {

    private String name;

    private int age;


    @Override
    public void save() throws Throwable {
        Helper.transact(em -> {
            
            // fill and save your entity
            
        });
    }

    @Override
    public void load(Object id) throws Throwable {
        
        Helper.transact(em -> {
            
            // load your entity and fill this pojo
            
        });

    }

}


```



### Create custom Vaadin components

If none of the previous options is enough, you can also integrate your own Vaadin components inside a Mateu MDD application. Any class which extends Vaadin's Component class can be shown.

In order to open you Vaadin component you can return it from any field or method annotated as an action or menu option:

```java

@MateuUI(path = "")
public class MyUI {

    @MenuOption
    public CustomComponent openCustomVaadinComponent;

}

```

Where `CustomComponent` would extend any Vaadin component. For instance:

```java

public class CustomComponent extends VerticalLayout {

}

```


## Expose your methods

Remember you can also expose your java methods. By default any of your entity methods which are annotated with `@Action` will be exposed as a button in the actions bar (inside the list view if it is a static method, or in the editor view if the method is not static).

If you want to expose any method in the application menu, you would simply add an action like the following to your menu:

```java

@MateuUI(path = "")
public class MyUI {

    @MenuOption(value = "Say hello", order = 1)
    public String hello(String name) {
        return "Hello " + name + "!";
    }


}

```
This line of code will add a menu option to your menu.

When this menu option is selected a view will be opened so the user can fill the parameters (if needed) and call your method.

**You can return any object**. **Mateu MDD will show the result in the right way!**.

Some sample return values are:

- void: a message of `Done` will be shown
- any java object: it will be shown
- Vaadin component: it will be added to the result view
- a JPQL query: a list view with the result will be shown
- an RPC query: a list view with the result will be shown
- an Action: the action will be executed and any view opened from the action will be shown
- a class: a CRUD will be opened to create, read, update and delete your entities




***

Continue with the manual at [create your model](Create-your-model).
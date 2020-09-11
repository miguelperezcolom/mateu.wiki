Mateu MDD is a light Java Model Driven Development (aka MDD) framework.

Model Driven Development means that your model (which is just an abstraction of your real business case) is the core of your application, and the user interface (UI) is just an expossure of parts of your model. Somehow, the UI emanates from the model.

So, you define your model using annotated java classes (tipically JPA entities, **though not only**) and Mateu-MDD inspects them to create on the fly a responsive web application to maintain your data.


![MDD](https://github.com/miguelperezcolom/mateu-mdd/blob/master/doc/images/mdd01.png?raw=true)


It's not only about writing code fast, but the resultant code is bullet proof. There are no mistakes and the app works as expected. My experience is that maintenances done with MDD never fail and I live much more peacefully. 

Since the written code is the minimum, there are no places to make coding errors;)

On the other side, a real application is not just maintaining entities with CRUD, but you need to add custom components. With Mateu MDD you can do it.

## Typical Mateu MDD workflow

These are the common choices for exposing you model entities, from the easiest one to the finest grained one. 

### Create your app

This is the first step. The only thing you have to do is to create a class which extends `SimpleMDDApplication` and annotate it wit the `@MateuMDDApplication` annotation.

```java

...

@MateuMDDApp(path = "")
public class MyApp extends SimpleMDDApplication {


}


```


### Expose your JPA entities with CRUDs

This is the simplest and most common action.

You just need to add a menu option to open a complete CRUD for your JPA entities, tipically by returning a class from any `@Action` annotated application method: 

```java

...

@MateuMDDApp(path = "")
public class MyApp extends SimpleMDDApplication {

    @Action
    public Class customers() {
       return Customer.class
    }

}


```


The method `customers`above will add a menu option to your menu so the user can open a CRUD for:

- listing your customers
- add new customers
- delete existing customers
- and call any business logic inside any of your Customer class methods you expose simply by annotating them with the @Action annotation.  


### Annotate your JPA entities

This is the natural following step.

Just by annotating your JPA class you can:

- add filters to the list view
- select columns which must appear in the list view
- select kpis which must appear in your list view
- prevent the user from adding or removing entities
- remove fields from the CRUD
- change the default presentation of a field
- expose methods as actions, so the use can trigger method calls 

If it is not enough, or if you do not want to pollute your JPA entity class with UI related stuff, you would consider the following steps.

### Create CRUDs (or lists or reports) from custom queries

If you want to customize the list view of the CRUD, you can:

- extend `AbstractJPQLCrudView`, if you want to customize the JPQL query
- implement the `RpcCrudView` interface, if you do not want to get the list of entities from a JPQL query 

If you do not want a CRUD, but just a list view, you can:

- extend `AbstractJPQLListView` and provide the JPQL query
- implement the `RpcView` interface, if you do not want to get the list elements from a non JPQL query 

And remember the target entity of our cruds can be a plain POJO instead of a JPA entity.

### Create POJOs

If you do now want to pollute your JPA entities with UI related stuff, you could create plain pojos to expose your JPA entities.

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
        System.out.println("save(" + Helper.toJson(this) + ")");
        Helper.transact(em -> {
            
            // fill and save your entity
            
        });
    }

    @Override
    public void load(Object id) throws Throwable {
        System.out.println("load(" + id + ")");
        setName("id = " + id);
        
        Helper.transact(em -> {
            
            // load your entity and fill this PMO
            
        });
    }

}


```


#### Use repositories instead of persistent pojos

TODO: completar

### Create custom Vaadin components

If none of the previous options is enough, you can also integrate your own Vaadin components inside a Mateu MDD application.

Any class which extends Vaadin's Component class can be shown.

In order to open you Vaadin component you can return it from any method annotated as an action:

```java

    @Action
    public Component openCustomVaadinComponent() {
        return new CustomComponent();
    } 

```




## Expose your methods

Remember you can also expose your classes methods. 

By default any of your entity methods which are annotated with `@Action` will be exposed as a button in the actions bar (inside the list view if it is a static method, or in the editor view if the method is not static).

If you want to expose any method in the application menu, you would simply add an action like the following to your menu:

```java

@MateuMDDApp(path = "")
public class MyApp extends SimpleMDDApplication {

    @Action(value = "Say hello", order = 1)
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
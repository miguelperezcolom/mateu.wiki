You can integrate your own [Vaadin components](https://vaadin.com/docs/v8/index.html) inside a Mateu application. Any class which extends Vaadin's Component class can be shown.

You have several ways to use your own native Vaadin components:

- use the `@FieldBuilder` annotation
- make your UI implement the `FieldBuilderProvider` interface
- embed it inside an editor 

### Annotate your field with @FieldBuilder

The `FieldBuilder` annotation allows you to change the components that Mateu creates, for an specific field.

So, you just annotate your field and provide the field builder:

```java

    @FieldBuilder(MyFieldBuilder.class)
    private String value;

```   
Here `MyFieldBuilder` must extend the `AbstractFieldBuilder` abstract class. 

Please check the project at Github for examples.

### Return it as a menu option

In order to open you Vaadin component you can return it from any field or method annotated as an action or menu option:

```java

    @MenuOption
    Component openCustomVaadinComponent;

```


### Implement the `FieldBuilderProvider` interface

Do this if you want to change the **default** field builder for a field type for the whole application.  

```java

/**
 * Created by miguel on 3/1/17.
 */
@MateuUI(path = "")
public class MyUI implements FieldBuilderProvider {

    // here your app stuff

    @Override
    public IFieldBuilder getFieldBuilder(FieldInterfaced field) {
        if (FareValue.class.equals(field.getType())) return new FareValueFieldBuilder();
        else return null;
    }
}

``` 

### Embed it inside an editor

If you want to embed any Vaadin component in your editor, you just need to create fields in your entity / pojo with the Vaadin component as type:

```java

@Getter@Setter
public class CustomFieldsPOJO {

    private String name;

    private int age;

    private String city;

    @SameLine
    private Button button = new Button("Fill rest of fields", e -> {
        setState("Baleares");
        setCountry("Spain");
        setTelephone("+34 629 60 21 88");
        setEmail("miguelperezcolom@gmail.com");
    });


    private String state;

    private String country;

    private String telephone;

    private String email;

}

```




## Remember

You can build client side components with Vaadin.

This is explained at the [Vaadin web page](https://vaadin.com/docs/v8/framework/gwt/gwt-overview.html).


***

Continue with the manual at [authentication](Authentication).
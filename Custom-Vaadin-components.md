You can integrate your own Vaadin components inside a Mateu MDD application.

Any class which extends Vaadin's Component class can be shown.

You have several ways to use your own native Vaadin components:

- use the `@FieldBuilder` annotation
- return it from a published method call
- use the `MDDOpenCustomComponentAction`
- overwrite the `getFieldBuilder` method of your application
- embed it in an editor 

### Annotate your field with @FieldBuilder

The `FieldBuilder` annotation allows you to change the components that Mateu MDD creates, for an specific field.

So, you just annotate your field and provide the field builder:

```java

    @FieldBuilder(MyFieldBuilder.class)
    private String value;

```   
Here `MyFieldBuilder` must extend the `AbstractFieldBuilder` abstract class. 

Please check the project at Github for examples.

### Return it from a method call

In order to open you Vaadin component you can return it from any method annotated as an action:

```java

    @Action
    public Component openCustomVaadinComponent() {
        return new CustomComponent();
    } 

```

### Open it from a menu option

Or create an action when building any menu:

```java

  // when building a menu

  l.add(new MDDOpenCustomComponentAction("Custom component", 
                                           CustomComponent.class));

```



### Overwrite the `getFieldBuilder` method of your application

Do this if you want to change the **default** field builder for a field type for the whole application.  

```java

/**
 * Created by miguel on 3/1/17.
 */
public class ERPApp extends BaseMDDApp {

    // here your app stuff

    @Override
    public AbstractFieldBuilder getFieldBuilder(FieldInterfaced field) {
        if (FareValue.class.equals(field.getType())) return new FareValueFieldBuilder();
        else return super.getFieldBuilder(field); // remember to call the super method ;)
    }
}

``` 

### Embed in an editor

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

        MDD.refreshUI();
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


You can view the result at [the demo website](http://mdddemo.mateu.io/public/showcasearea/mainmodule/fields/morefields/vaadincomponentfields).




***

Continue with the manual at [authentication](Authentication).
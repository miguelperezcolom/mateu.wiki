You can integrate your own Vaadin components inside a Mateu MDD application.

Any class which extends Vaadin's Component class can be shown.

You have several ways to use your own native Vaadin components:

- use the `@FieldBuilder` annotation
- return it from a published method call
- use the `MDDOpenCustomComponentAction`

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


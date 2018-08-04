You can provide a subclass of `AbstractStylist` for changing the styles of an editor according to the model data.

In this class, you can provide methods to know which css classes must be added to any component of your editor form.

You can also provide methods to know if the editor actions must be enabled or disabled.

Here you have an example:

```java

public class MyStylist extends AbstractStylist<StyledDemoEntity> {

    // there is a visibleWhenLessThan10Styles field in the StyledDemoEntity class

    public List<String> getVisibleWhenLessThan10Styles(StyledDemoEntity model) {
        return Arrays.asList((model.getValue() >= 10)?"hidden":"");
    }


    // there is an aux field in the StyledDemoEntity class

    public boolean isAuxVisible(StyledDemoEntity model) {
        return model.getValue() > 25;
    }


    // there is a myAction method in the StyledDemoEntity class

    public boolean isMyActionEnabled(StyledDemoEntity model) {
        return model.getValue() > 20;
    }

}

```

The only thing left to do is to annotate the entity class to tell Mateu MDD which stylist it should use:


```java

@Stylist(MyStylist.class)
public class StyledDemoEntity {

  ...

}

```

## Available CSS classes

Here comes the list of available CSS classes:

> PENDIENTE

You can also create your own css classes as explained here.

> PENDIENTE

# Styling grids

> PENDIENTE



You can add some methods to your class for styling it depending on your model values.


In this class, you can provide methods to know which css classes must be added to any component of your editor form.

You can also provide methods to know if the editor fields must be visible or hidden.

You can also provide methods to know if the editor actions must be enabled or disabled.


Here you have an example:


```java
@Entity
@Getter@Setter
public class StyledItselfDemoEntity {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private long id;


    private String stringField = "zzzz";

    private int value;

    private String visibleWhenLessThan10 = "visible when value is lower than 10";

    transient String visibleWhenMoreThan10 = "visible when value is greater than 10";

    private String aux;

    @Action
    public void myAction() {
        System.out.println("my action called");
    }







    public List<String> getVisibleWhenLessThan10Styles(StyledDemoEntity model) {
        return Arrays.asList((model.getValue() >= 10)?"hidden":"");
    }

    public List<String> getVisibleWhenMoreThan10Styles(StyledDemoEntity model) {
        return Arrays.asList((model.getValue() <= 10)?"hidden":"");
    }


    public boolean isAuxVisible(StyledDemoEntity model) {
        return model.getValue() > 25;
    }

    public boolean isMyActionEnabled(StyledDemoEntity model) {
        return model.getValue() > 20;
    }


}

```

If you do not want to pollute your model class with style related stuff, you can move all of this logic to a separate class.

You can provide a subclass of `AbstractStylist` for changing the styles of an editor according to the model data.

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

The list of available CSS classes in as constant values at the `io.mateu.mdd.core.CSS` class:

```java

package io.mateu.mdd.core;

public class CSS {

    public static final String GREENBGD = "mdd-green-bgd";
    public static final String ORANGEBGD = "mdd-orange-bgd";
    public static final String REDBGD = "mdd-red-bgd";
    public static final String YELLOWBGD = "mdd-yellow-bgd";
    public static final String BROWNBGD = "mdd-brown-bgd";
    public static final String GREYBGD = "mdd-grey-bgd";
    public static final String WHITEBGD = "mdd-white-bgd";
    public static final String BLUEBGD = "mdd-blue-bgd";

    public static final String CANCELLED = "cancelled";
    public static final String NOPADDING = "nopadding";

    ...
}

```

# Styling grids

There are 2 ways to style grids:

- by annotating column fields with the `CellStyleGenerator` annotation
- by making your entity implement the `GridDecorator` interface and overriding the `decorateGrid` method 

## Annotate fields with @CellStyleGenerator

Let's say you have a column which is inferred from a field of your row class.

You only need to annotate the field with the `CellStyleGenerator` annotation to provide a class for knowing which css styles must be added to each cell.

That class must implement the `ICellStyleGenerator` interface.

Here you have an exampple:

```java

    @CellStyleGenerator(SentCellStyleGenerator.class)
    private boolean sent;

```

Where the `SentCellStyleGenerator` class is something like this:

```java

/**
 * Created by miguel on 24/4/17.
 */
public class SentCellStyleGenerator implements ICellStyleGenerator {

    @Override
    public String getStyles(Object row, Object value) {
        return (value != null && value instanceof Boolean && ((Boolean)value))
                                  ?"success":"info";
    }

    @Override
    public boolean isContentShown() {
        return false;
    }
}

```

 

## Implement the GridDecorator interface

You can access the Vaadin Grid component and modify it from within your entiry class.

To do it, you just need to implement the `GridDecorator` interface.


Here you have an example:

```java

@Entity
@Getter@Setter
public class GridDecoratorDemoEntity implements GridDecorator {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private long id;


    @SearchFilter
    private String stringField;

    private int intField;


    @Override
    public void decorateGrid(Grid grid) {
        grid.getColumn("stringField").setStyleGenerator(new StyleGenerator() {
            @Override
            public String apply(Object o) {
                return (((Integer)((Object[])o)[3]) > 20)?"green":"";
            }
        });
    }
}

```

Please note that with this option you have **full control** on the Vaadin Grid component of your list view.

## Use your own CSS

In order to use you own css, you can add links to your own css files.

If you want to add your own css files you must follow the following steps:

- add your css files under the `src/main/webapp` directory
- override the main servlet and UI class as below

```java

@WebServlet(urlPatterns = {"/app", "/app/*", "/VAADIN", "/VAADIN/*"}, 
   name = "MyCustomServlet", asyncSupported = true, loadOnStartup = 100)
@VaadinServletConfiguration(ui = CustomUI.class, productionMode = false)
public class CustomServlet extends MDDVaadinServlet {
}

```

and 

```java

@Theme("mytheme")
@StyleSheet("/css/all.css")
public class CustomUI extends MDDUI {
}



```

Please note that you can also add images and other contents under the `src/main/webapp` directory.

***

Continue with the manual at [custom Vaadin components](Custom-Vaadin-components).
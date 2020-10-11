Mateu UIs are in fact simple Vaadin UIs, so the same theme mechanism of Vaadin can be applied to Mateu. If you want to overwrite the default styles of your Mateu UI, just create a project with your own theme, extending Mateu's theme, and use it by stating it at the `@MateuUI`annotation:

```java

@MateuUI(path = "", theme="myTheme")
public class MyUI extends MateuUI {

    @Home
    public String msg = "Hello world";

}

```

You just need to take into account that your theem should extend the `mateu` theme, unless you want to view strange things ;)


```scss

@import "../mateu/mateu.scss";

@mixin myTheme {
  @include mateu;

  // Insert your own theme rules here

}

```

You can find a complete explanation of Vaadin Themes [here](https://vaadin.com/docs/v8/framework/themes/themes-overview.html).

Mateu theme simply extends the Vaadin [Valo theme](https://vaadin.com/docs/v8/framework/themes/themes-valo.html), so all of the variables and configuration that you can use with the [Valo theme](https://vaadin.com/docs/v8/framework/themes/themes-valo.html) can also be used inside your theme.

## Typical customizations

There are some things you would surely want to customize, when creating your Mateu UIs. Let's check them.

### Favicon

### Header image

### Header background color



Mateu UIs are in fact simple Vaadin UIs, so the same theme mechanism of Vaadin can be applied to Mateu. If you want to overwrite the default styles of your Mateu UI, just create a project with your own theme, extending Mateu's theme, and use it by stating it at the `@MateuMDDUI`annotation:

```java

@MateuMDDUI(path = "", theme="myTheme")
public class MyUI extends MateuUI {

    @Home
    public String msg = "Hello world";

}

```

You just need to take into account that your theem should extend the `mateumddtheme` theme, unless you want to view strange things ;)

```sass

@import "../mateumddtheme /mateumddtheme.scss";

@mixin myTheme {
  @include mateumddtheme;

  // Insert your own theme rules here

}

```

You can find a complete explanation of Vaadin Themes [here](https://vaadin.com/docs/v8/framework/themes/themes-overview.html).
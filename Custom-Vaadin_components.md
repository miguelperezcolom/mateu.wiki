You can integrate your own Vaadin components inside a Mateu MDD application.

Any class which extends Vaadin's Component class can be shown.

In order to open you Vaadin component you can return it from any method annotated as an action:

```java

    @Action
    public Component openCustomVaadinComponent() {
        return new CustomComponent();
    } 

```

Or create an action when building any menu:

```java

  // when building a menu

  l.add(new MDDOpenCustomComponentAction("Custom component", 
                                           CustomComponent.class));

```


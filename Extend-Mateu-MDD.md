We can create our own Vaadin components and show them inside our Mateu MDD application.

In order to do it we must use the `MateuUI.showAtCenter(Component vaadinComponent)` and the `MateuUI.showInWindow(String caption, Component vaadinComponent, CloseListener closeListener)` methods.


We can for instance do it from inside a menu option:

```java

 new AbstractAction("Test x") {
   @Override
   public void run() {

     MateuUI.showAtCenter(new Label("Hola!!!"));

   }
 }

```


or from an entity method when published as an @Action:

```java

    @Action(name = "Test 1", notifyDone = false)
    public void test1() {

        MateuUI.showAtCenter(new Label("Hola!!!"));

    }

    @Action(name = "Test 2", notifyDone = false)
    public void test2() {

        MateuUI.showInWindow("Hola", new Label("Hola mundo"), e -> System.out.println("cerrado!"));

    }

```





## Nota

Aquí falta explicar como crear tus propias anotaciones y componentes o como personalizar el estilo con un tema propio. 

Además, añadir otros UIs con sus urls, etc.
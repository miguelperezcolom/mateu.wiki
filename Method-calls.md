Sometimes you want to give the user the chance to trigger a method, which holds some logic and which resides in one of your classes. You can do it by creating a menu option or by creating an action inside a form.

In order to create a menu option for your java method you can do it like this:

```java

@MateuUI(path = "")
public class SimpleUI {

    @Menuoption
    public String sayHello(String yourName) {
        return "Hello " + yourName;
    }

}


```

Alternatively, if your logic is big enough, you can create a class which implements the `Runnable` interface like this:

```java

@Getter@Setter
public class MyCommand implements Runnable {

    // all parameters from the contructor will be requested
    // to the user, before running it

    String parameter1;

    String parameter2;

    @Override
    public void run() {

        // here your logic

    }

}

```

And publish it like this:

```java

@MateuUI(path = "")
public class SimpleUI {

    @Menuoption
    MyCommand doSomething;

}


```
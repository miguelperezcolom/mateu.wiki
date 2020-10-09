Declaring a form in Mateu is so easy as creating a class. Mateu will use java reflection to infer all of the form fields and form actions and you can use annotations to change the default behavior of Mateu.

So, a form to send an email could be something like this:

```java

@MateuUI(path = "/form")
public class MyForm {

    String email;

    String subject;

    @TextArea
    String body;

    @Action(icon = VaadinIcons.ENVELOPE)
    public void send() throws Throwable {
        // send the email
    }

}

```

Which we could publish in this way:

```java

@MateuUI(path = "")
public class SimpleUI {

    @MenuOption
    MyForm senEmail;

}

```

Or this way:

```java

@MateuUI(path = "")
public class SimpleUI {

    @Home
    MyForm senEmail;

}

```

Which would become something like this:

AQUÍ UNA FOTO DEL FORMULARIO


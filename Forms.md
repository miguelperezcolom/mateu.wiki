Declaring a form in Mateu is so easy as creating a class. Mateu will use java reflection to infer all of the form fields and form actions and you can use annotations to change the default behavior of Mateu.

```java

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



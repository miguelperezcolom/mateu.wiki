Declaring a form in Mateu is so easy as creating a class. Mateu will use java reflection to infer all of the form fields and form actions and you can use annotations to change the default behavior of Mateu.

So, a form to send an email could be something like this:

```java
package com.example.demo;

import io.mateu.mdd.shared.annotations.MainAction;
import io.mateu.mdd.shared.annotations.MateuUI;
import io.mateu.mdd.shared.annotations.TextArea;
import lombok.Getter;
import lombok.Setter;
import org.springframework.context.annotation.Scope;
import org.springframework.stereotype.Service;

@MateuUI("/form")
@Service@Scope("prototype")
@Getter@Setter
public class SimpleForm {

    String email;

    String subject;

    @TextArea
    String body;

    @MainAction
    public void send() {
        // send the email
    }
    
}
```

Please note the `@Getter` and `@Setter` lombok annotations, as fields without getters will not be shown and fields without setters will not be editable. Annotating it as a `@Service` is optional, but it will allow you to inject any bean if you need to. The form above would become something like this:

<p align="center"><img src="https://github.com/miguelperezcolom/mateu-mdd/blob/master/doc/images/simpleform.png?raw=true" width="545"/></p>

If you want to include the form as a menu option in a bigger application, you only need to put it as a `@MenuOption` annotated field like this:

```java

@MateuUI(path = "")
public class SimpleUI {

    @MenuOption
    SimpleForm sendEmail;

}

```

Please visit [https://github.com/miguelperezcolom/mateu-mdd/tree/master/demo-remote](https://github.com/miguelperezcolom/mateu-mdd/tree/master/demo-remote) for a complete reference.

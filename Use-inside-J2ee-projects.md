## Step 1: Have an standard web project

Obviously you need a valid java web project.

## Step 2: Add Mateu dependency

```xml
    <dependency>
      <groupId>io.mateu</groupId>
      <artifactId>mdd-j2ee</artifactId>
      <version>${mateu.version}</version>
    </dependency>

```

## Step 3: Ensure it uses the servlet 3+ specification


## Step 4: Create your Mateu UIs like always

Nothing special is required.

```java

package com.example.demo.uis;

import io.mateu.mdd.core.annotations.Action;
import io.mateu.mdd.core.annotations.MateuMDDUI;
import io.mateu.mdd.core.app.MateuUI;

@MateuMDDUI(path = "/myui")
public class MyUI extends MateuUI {

    @Action
    public String hello() {
        return "Hello world";
    }

}

```

When you run you web application, you will find your ui at [http:localhost:8080/myui](http:localhost:8080/myui) (for the code above) as expected:


<p align="center"><img src="https://github.com/miguelperezcolom/mateu-mdd/blob/master/doc/images/myui.png?raw=true" width="600"/></p>
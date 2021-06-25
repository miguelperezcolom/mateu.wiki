## Step 1: Have an standard web project

Obviously you need a valid java web project. If you are creating a new project, you could check [this link](Create-your-project).

## Step 2: Add Mateu dependency

```xml

<dependency>
  <groupId>io.mateu</groupId>
  <artifactId>mdd-j2se</artifactId>
  <version>0.0.27</version>
  <exclusions>
      <exclusion>
          <groupId>io.mateu</groupId>
          <artifactId>prelombok</artifactId>
      </exclusion>
  </exclusions>
</dependency>

```

This dependency will also add eclipselink so, if you already have 

## Step 3: Ensure it uses the servlet 3+ specification

In case you have a `web.xml` file:

```xml
<web-app xmlns="http://xmlns.jcp.org/xml/ns/javaee"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://xmlns.jcp.org/xml/ns/javaee
         http://xmlns.jcp.org/xml/ns/javaee/web-app_3_1.xsd"
         version="3.1">
</web-app>
```

## Step 4: Create your Mateu UIs like always

Nothing special is required.

```java

package com.example.demo.uis;

import io.mateu.mdd.core.annotations.Home;
import io.mateu.mdd.core.annotations.MateuUI;

@MateuUI(path = "/myui")
public class MyUI {

    @Home
    String msg = "Hello world";

}

```

When you run you web application, you will find your ui at [http:localhost:8080/myui](http:localhost:8080/myui) (for the code above) as expected:


<p align="center"><img src="https://github.com/miguelperezcolom/mateu-mdd/blob/master/doc/images/myui.png?raw=true" width="600"/></p>
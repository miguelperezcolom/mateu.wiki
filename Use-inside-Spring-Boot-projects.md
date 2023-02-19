## Step 1: Have an Spring Boot web project

Obviously you need a valid spring boot project, with **Web** and **Data JPA** enabled. If not, you should go to [Spring Boot Initializr](https://start.spring.io/) and create a new project with the **Web** and the **Data JPA** dependency. Please note that, if you add the Data JPA dependency, you will surely want to add also a database dependency (e.g. **H2**).

As per today Spring boot 3.x is not supported yet. Since version 3 Spring is based on jakarta Servlet instead of HttpServlet, so some things were broken. I will do something to make Mateu work on springboot 3 but, for the moment, stick to spring boot 2.x. Thanks ;)


## Step 2: Add Mateu dependency

```xml

<dependency>
    <groupId>io.mateu</groupId>
    <artifactId>mdd-springboot</artifactId>
    <version>1.1.55</version>
</dependency>

```

**NOTE:** if using jdk>=17 the you whould pass the following paramneter to the jvm

`--add-opens java.base/java.lang=ALL-UNNAMED`


## Step 3: Create your Mateu UIs like always

Nothing special is required.

```java

package com.example.demo.uis;

import io.mateu.mdd.shared.annotations.Home;
import io.mateu.mdd.core.annotations.MateuUI;

@MateuUI(path = "/myui")
public class MyUI {

    @Home
    String msg = "Hello world";

}

```

When you run you spring boot application, you will find your ui at [http:localhost:8080/myui](http:localhost:8080/myui) (for the code above) as expected:


<p align="center"><img src="https://github.com/miguelperezcolom/mateu-mdd/blob/master/doc/images/myui.png?raw=true" width="600"/></p>
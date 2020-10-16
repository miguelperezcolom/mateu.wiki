## Step 1: Have an Spring Boot web project

Obviously you need a valid spring boot project, with **Web** and **Data JPA** enabled. If not, you should go to [Spring Boot Initializr](https://start.spring.io/) and create a new project with the **Web** and the **Data JPA** dependency. Please note that, if you add the Data JPA dependency, you will surely want to add also a database dependency (e.g. **H2**).


## Step 2: Add Mateu dependency and repository

```xml

<repositories>
  <repository>
    <id>mateu-central</id>
    <url>http://nexus.mateu.io/repository/mateu-central</url>
  </repository> 
</repositories>

...

<dependency>
    <groupId>io.mateu</groupId>
    <artifactId>mdd-springboot</artifactId>
    <version>0.0.14</version>
</dependency>

```


## Step 3: Create your Mateu UIs like always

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

When you run you spring boot application, you will find your ui at [http:localhost:8080/myui](http:localhost:8080/myui) (for the code above) as expected:


<p align="center"><img src="https://github.com/miguelperezcolom/mateu-mdd/blob/master/doc/images/myui.png?raw=true" width="600"/></p>
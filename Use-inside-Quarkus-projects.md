## Step 1: Have an Quarkus web project

You should already have a Quarkus project with the following dependencies:

```xml

    <dependency>
      <groupId>io.quarkus</groupId>
      <artifactId>quarkus-hibernate-validator</artifactId>
    </dependency>
    <dependency>
      <groupId>io.quarkus</groupId>
      <artifactId>quarkus-undertow-websockets</artifactId>
    </dependency>
    <dependency>
      <groupId>io.quarkus</groupId>
      <artifactId>quarkus-undertow</artifactId>
    </dependency>
    <dependency>
      <groupId>io.quarkus</groupId>
      <artifactId>quarkus-hibernate-orm-panache</artifactId>
    </dependency>
    <dependency>
      <groupId>io.quarkus</groupId>
      <artifactId>quarkus-arc</artifactId>
    </dependency>

    <!-- here any database you want -->
    <dependency>
      <groupId>io.quarkus</groupId>
      <artifactId>quarkus-jdbc-h2</artifactId>
    </dependency>

```


## Step 2: Add Mateu dependency

```xml

<dependency>
    <groupId>io.mateu</groupId>
    <artifactId>mdd-quarkus</artifactId>
    <version>0.0.25</version>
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

When you run you quarkus application, you will find your ui at [http:localhost:8080/myui](http:localhost:8080/myui) (for the code above) as expected:


<p align="center"><img src="https://github.com/miguelperezcolom/mateu-mdd/blob/master/doc/images/myui.png?raw=true" width="600"/></p>
## Step 1: Have an Spring Boot web project

Obviously you need a valid spring boot project, with **Reactive Web** (Webflux) enabled. If you do not have it already, you should create it from IntelliJ or go to [Spring Boot Initializr](https://start.spring.io/) and create a new project with the **Reactive Web** dependency.

**As per today only Spring boot 3 is supported.**

## Step 2: Add Mateu dependency

```xml

<dependency>
    <groupId>io.mateu</groupId>
    <artifactId>embedded-front</artifactId>
    <version>3.0-alpha.48</version>
</dependency>

```



## Step 3: Create your Mateu UI

Nothing special is required. Just annotate your class with `@MateuUI`:

```java

package com.example.demo;

import io.mateu.core.domain.uidefinition.shared.annotations.MateuUI;

@MateuUI("")
public class HelloWorld {

}

```

When you run you spring boot application, you will find your ui at [http:localhost:8080](http:localhost:8080) (for the code above) as expected:


<p align="center"><img src="images/helloworld.png?raw=true" width="600"/></p>
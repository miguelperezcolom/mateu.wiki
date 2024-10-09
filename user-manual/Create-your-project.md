## Step 1: Have an Spring Boot web project

Obviously you need a valid spring boot project, with **Reactive Web** (Webflux) enabled. If you do not have it already, you should create it from IntelliJ or go to [Spring Boot Initializr](https://start.spring.io/) and create a new project with the **Reactive Web** dependency.

**As per today only Spring boot 3 is supported.**

## Step 2: Add Mateu dependency

In case you are using maven:

```xml
<dependency>
    <groupId>io.mateu</groupId>
    <artifactId>embedded-front</artifactId>
    <version>3.0-alpha.51</version>
</dependency>
```

Or, in case you are using Gradle:

```kotlin
    implementation("io.mateu:embedded-front:3.0-alpha.51")
    annotationProcessor("io.mateu:annotation-processing:3.0-alpha.51")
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
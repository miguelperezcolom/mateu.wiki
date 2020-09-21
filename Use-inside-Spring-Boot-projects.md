## Step 1: Have an Spring Boot web project

Obviously you need a valid spring boot project, with Web enabled. If not, you should go to [Spring Boot Initializr](https://start.spring.io/) and create a new project with the Web dependency.


## Step 2: Add Mateu dependency

```xml
<dependency>
    <groupId>io.mateu</groupId>
    <artifactId>mdd-springboot</artifactId>
    <version>0.0.13</version>
</dependency>

```

## Step 3: Add io.mateu.mdd.springboot to your components scan

Just add the `scanBasePackages`attribute for the `@SpringBootApplication` annotation, with your base package and `io.mateu.mdd.springboot`, like below:

```java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication(scanBasePackages = {"com.example.demo", "io.mateu.mdd.springboot"})
public class DemoApplication {

	public static void main(String[] args) {
		SpringApplication.run(DemoApplication.class, args);
	}

}

```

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

When you run you spring boot application, you will find your ui at [http:localhost:8080/myui](http:localhost:8080/myui) (for the code above) as expected.


<p align="center"><img src="https://github.com/miguelperezcolom/mateu-mdd/blob/master/doc/images/myui.png?raw=true" width="600"/></p>
## Step 1: Have an Spring Boot web project with Mateu

That means a valid spring boot 3 project, with **Reactive Web** and **Mateu** as explained at [Create your project](Create-your-project).

## Step 2: Add JPA dependencies

```xml

<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-jpa</artifactId>
</dependency>

<dependency>
    <groupId>com.h2database</groupId>
    <artifactId>h2</artifactId>
    <scope>runtime</scope>
</dependency>

<dependency>
    <groupId>io.mateu</groupId>
    <artifactId>mdd-jpa</artifactId>
    <version>2.2.29</version>
</dependency>

```


## Step 3: Create your entity

Nothing special is required.

```java

package com.example.demoremote.domains.nfl.entities;

import lombok.AllArgsConstructor;
import lombok.Getter;
import lombok.NoArgsConstructor;
import lombok.Setter;

import jakarta.persistence.Entity;
import jakarta.persistence.Id;
import java.util.UUID;

@Entity
@Getter@Setter@AllArgsConstructor@NoArgsConstructor
public class Team {

    @Id
    private String id;

    private String name;

    @Override
    public String toString() {
        return name != null?"" + name:"No name";
    }
}

```

## Step 4: Add a menu option to open the crud

```java

    @MenuOption
    private JpaCrud<Team> teams;

```

When you run you spring boot application, you will find your ui at [http:localhost:8080](http:localhost:8080) (for the code above) as expected:


<p align="center"><img src="https://github.com/miguelperezcolom/mateu-mdd/blob/master/doc/images/teams.png?raw=true" width="600"/></p>
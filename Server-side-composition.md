As Mateu UIs are described using just plain java we can just leverage Maven dependencies to split our UIs in simple java modules which we can later add as dependencies in any project.

Just as simple as that.

This is the pom.xml file that you would typically write to define a module containing UI classes:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    
    <!-- ... -->


    <dependencies>

        <!-- ... -->

        <dependency>
            <groupId>io.mateu</groupId>
            <artifactId>demo-app-definition</artifactId>
            <version>1.0-SNAPSHOT</version>
        </dependency>
    </dependencies>

    <!-- ... -->
</project>

```

So you can just use the Maven dependency mechanism for building modular UIs.
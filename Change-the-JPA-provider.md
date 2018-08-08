Mateu MDD uses [Eclipselink](http://www.eclipse.org/eclipselink/) as it's default JPA provider.

Anyway, you can change it for any other JPA 2.1 compliant JPA provider.

Some great JPA providers are [OpenJPA](http://openjpa.apache.org/), [Hibernate](http://hibernate.org/) or [Datanucleus](http://www.datanucleus.org/).

In order to change it you must modify the pom.xml file.

Here you see how to do use Mateu MDD with OpenJPA:

```xml


<!-- https://mvnrepository.com/artifact/org.apache.openjpa/openjpa-all -->
<dependency>
    <groupId>org.apache.openjpa</groupId>
    <artifactId>openjpa-all</artifactId>
    <version>3.0.0</version>
</dependency>


```


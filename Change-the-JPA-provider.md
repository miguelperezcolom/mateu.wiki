Mateu MDD uses [Eclipselink](http://www.eclipse.org/eclipselink/) as it's default JPA provider.

Anyway, you can change it for any other JPA 2.1 compliant JPA provider.

Some great JPA providers are [OpenJPA](http://openjpa.apache.org/), [Hibernate](http://hibernate.org/) or [Datanucleus](http://www.datanucleus.org/).

In order to change it you must modify the pom.xml file.

Here you see how to do use Mateu MDD with DataNucleus:

```xml


    <dependency>
      <groupId>io.mateu</groupId>
      <artifactId>mdd-core</artifactId>
      <version>0.0.2-SNAPSHOT</version>


      <!-- exclude eclipselink -->
      <exclusions>
        <exclusion>
          <groupId>org.eclipse.persistence</groupId>
          <artifactId>eclipselink</artifactId>
        </exclusion>
      </exclusions>

    </dependency>

    <!-- add your desired jpa provider -->
    <dependency>
      <groupId>org.datanucleus</groupId>
      <artifactId>datanucleus-accessplatform-jpa-rdbms</artifactId>
      <version>4.0.0-release</version>
      <type>pom</type>
    </dependency>


```



***

Continue with the manual at [deploy your app](Deploy-your-app).
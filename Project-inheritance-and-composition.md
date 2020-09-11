Mateu MDD applications are just plain java projects with plain java classes. This means that all the benefits of java are there for you, and the same happens with maven and its dependencies mechanism.

This allows you to easily structure your applications by extending another ones, or composing them by including areas or modules of other projects. You just need to simply use java the right way.

For instance you could have an ERP application (an horizontal solution which supports invoicing and payments) and several vertical solutions which just extend the ERP.

![](http://yuml.me/addc9377.svg)

It is a very easy to understand schema and you can build extremely complicated and modular applications this way.

## Extending persistence units

In order to extend persistence units Mateu MDD includes a maven plugin so you can create new persistence units from existing ones.

You just need to include the following code in your pom.xml:

```xml
  <build>
    <plugins>
...
      <plugin>
        <groupId>io.mateu.jpa-utils</groupId>
        <artifactId>pujoiner-plugin</artifactId>
        <version>0.0.1</version>

        <configuration>
          <puname>yourapp</puname>
          <extendspu>anotherpu</extendspu>
        </configuration>

        <executions>
          <execution>
            <phase>compile</phase>
            <goals>
              <goal>procesarpus</goal>
            </goals>
          </execution>
        </executions>

      </plugin>

...

    </plugins>
  </build>



```

As a result you will have a new persistence.xml file including all entities from the dependant persistence units and your own persistence unit. 

 



***

Continue with the manual at [change the JPA provider](Change-the-JPA-provider).


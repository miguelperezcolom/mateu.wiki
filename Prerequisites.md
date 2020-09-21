## Maven and JDK >= 11 needed

Mateu MDD needs maven and java 11+.

## Parameter names

To enable parameter name discovering you should pass a `-parameter` argument to the java compiler. Just add the following to your project's pom:

```xml

<project ...>

  ...

  <build>
    <plugins>

      ...

      <plugin>
        <groupId>org.apache.maven.plugins</groupId>
        <artifactId>maven-compiler-plugin</artifactId>
        <configuration>
          <source>11</source>
          <target>11</target>

          <compilerArgs>
            <arg>-parameters</arg>
          </compilerArgs>

        </configuration>
      </plugin>

    </plugins>
  </build>

</project>


```

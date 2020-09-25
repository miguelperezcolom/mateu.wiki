## Maven and JDK >= 11 needed

Mateu MDD needs maven and java 11. (para java11+ necesito resolver la dependencia a nashorn)

## Make parameter names visible

Mateu uses java reflection to infer the right components. Unfortunately parameter names appear as `arg0`, `arg1`, ..., `argn` by default. To enable parameter name discovering you should pass a `-parameter` argument to the java compiler, just add the following xml to your project's pom:

```xml

<project ...>

  ...

  <build>
    <plugins>

      ...

      <plugin>
        <groupId>org.apache.maven.plugins</groupId>
        <artifactId>maven-compiler-plugin</artifactId>
        <version>3.8.1</version>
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

## Enable annotation processing

Mateu MDD uses annotation processors at some parts so, in your IDE, enable annotation processing.

## Maven and JDK >= 1.8 needed

Mateu needs maven (or gradle, if you prefer) and java 1.8+.


## Javascript engine available

Mateu uses a javascript engine to evaluate some expressions inside some annotations (e.g. `@VisibleIf`, `@EnabledIf`, ...). Please be aware that if you want to use this functionality **above java 11** you need to explicitely add a valid javascript engine to your project. Please read [https://michel-kraemer.github.io/citeproc-java/using/javascript-engines/](https://michel-kraemer.github.io/citeproc-java/using/javascript-engines/).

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

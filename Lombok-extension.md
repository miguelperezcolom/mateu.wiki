As you know Mateu MDD main target is to write less lines of code.

Tired of writing the same code and annotations, I extended lombok to recognise a new `@MateuMDDEntity` annotation.

`@MateuMDDEntity` injects valid `equals`, `hashCode` and `toString` methods, and annotates your class with `@Entity`, `@Getter` and `@Setter` annotations.

So

```java
@Entity@Getter@Setter
public class Tarea {

    @Id@GeneratedValue
    private long id;

    private String name = "Tarea creada " + LocalDateTime.now();


    @Override
    public int hashCode() {
        return getClass().hashCode();
    }

    @Override
    public boolean equals(Object obj) {
        return this == obj ||
                (id > 0 && obj != null
                        && obj instanceof Tarea
                        && id == ((Tarea) obj).getId());
    }

    @Override
    public String toString() {
        return name != null?name:"Tarea " + getId();
    }

}
```

becomes

```java
@MateuMDDEntity
public class Tarea {

    @Id@GeneratedValue
    private long id;

    private String name = "Tarea creada " + LocalDateTime.now();

}
```

As usual with lombok annotations, you can use the verbose way. Your methods and annotations will be respected.


## Intellij plugin

Unfortunately forking and customizing the Lombok plugin was not enough. 

Intellij Lombok plugin actually rewrites lombok, so it does not recognise the `@MateuMDDEntity` annotation.

In order to make it work, if you want to use the `@MateuMDDEntity` entity, you should install the [Mateu MDD plugin for Intellij](https://plugins.jetbrains.com/plugin/13135-mateu-mdd-plugin), which is just a fork of the awesome [Michail Plushnikov's Lombok Plugin](https://plugins.jetbrains.com/plugin/6317-lombok/).


## Why not just JSR 269?

Good question ;)

The truth is that extending Lombok with your own annotations is a hard work. And also you need to create a Intellj plugin if you want Intellij to recognise your own annotations.

Anyway, java annotation processing is only for generating new classes. You can not modify existing ones.

So, I actually need to extend lombok :(


## That's all?

No. I am currently thinking about creating my own DSl, so you can write something like

```java
public class MateuMDDEntity {

    @Id@GeneratedValue
    private long id;

    private String name = "Tarea creada " + LocalDateTime.now();

}
```

and avoid lombok and custom intellij plugins.

If the force is with me ;)






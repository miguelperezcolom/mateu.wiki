Jinq makes it easy to query our entities using a streams approach.

While JPA is great for persisting our entities, it is usually easier to query them by using Jinq rather than by using JPQL.

Mateu MDD includes Jinq dependencies, so you only need to use it. E.g.:

```java

    Helper.notransact(em -> {

        Helper.getSstreams().streamAll(em, Country.class)
                        .forEach(c -> System.out.println(c.getName()));

    });


```

Please visit http://www.jinq.org/ for more info.
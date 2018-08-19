Mateu MDD uses JPA under the hood, so Mateu MDD supports any database supported by your JPA provider.

Please note that, in Mateu MDD archetypes, the default JPA provider is [Eclipselink](http://www.eclipse.org/eclipselink/).

One way to change the database is by providing java properties when running your app

```
mvn jetty:run \
-Djavax.persistence.jdbc.url=jdbc:postgresql://localhost:5432/yourdatabase
...
```

Remember you can specify a properties file by issuing:

```
mvn jetty:run \
-Dappconf=your_properties_file_path
...
```


Here are the postgresql database related properties:

```
javax.persistence.jdbc.url=jdbc:postgresql://localhost:5432/mateu-mdd
javax.persistence.jdbc.driver=org.postgresql.Driver
javax.persistence.jdbc.user=postgres
javax.persistence.jdbc.password=aa
eclipselink.target-database=io.mateu.common.model.util.MiPostgreSQLPlatform
```

Please note that they are not mateu-mdd related but pure jpa / eclipselink properties. 

### A different database in production

Obviously you just need to provide a different set of properties if you want to use a different database in production than the one you use during development.

While both databases are supported by your JPA provider everything should work.


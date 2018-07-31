Mateu-MDD uses [Eclipselink](http://www.eclipse.org/eclipselink/) under the hood, so Mateu-MDD supports any database supported by Eclipselink.

One way to change the database is by providing a java property when running your app

```
mvn jetty:run \
-Djavax.persistence.jdbc.url=jdbc:postgresql://localhost:5432/yourdatabase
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
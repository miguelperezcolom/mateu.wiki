Mateu-MDD uses Eclipselink under the hood, so Mateu-MDD supports any database supported by Eclipselink.

You can change the database by proving a java property when running your app

```
mvn jetty:run \
-Djavax.persistence.jdbc.url=jdbc:postgresql://localhost:5432/yourdatabase
```

Here are si

```
javax.persistence.jdbc.url=jdbc:postgresql://localhost:5432/mateu-mdd
###tmpurl=http://tmp
###tmpdir=/Users/miguel/tmpnginx
appname=Your Mateu-MDD app
defaultpuname=yourapp

eclipselink.logging.level=WARNING
eclipselink.weaving=static
javax.persistence.jdbc.driver=org.postgresql.Driver
javax.persistence.jdbc.user=postgres
javax.persistence.jdbc.password=aa

eclipselink.ddl-generation=create-or-extend-tables
eclipselink.ddl-generation.output-mode=database
eclipselink.jdbc.uppercase-columns=true
eclipselink.jpa.uppercase-column-names=true

eclipselink.target-database=io.mateu.common.model.util.MiPostgreSQLPlatform

```
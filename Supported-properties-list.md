There are some properties which Mateu-MDD applications support.

Some of them are Mateu MDD proprietary properties, and most of them come from eclipselink or jetty.

So for example you could use them to change the jetty port:

```
mvn jetty:run -Djetty.port=8083
``` 

Or the database url:

```
mvn jetty:run \
-Djavax.persistence.jdbc.url=jdbc:postgresql://localhost:5432/yourdatabase
```

## Using a properties file

Mateu MDD will look for a `appconf.properties` file in the classpath.

You could also state a properties file when running your app:

`
mvn jetty:run -Dappconf=/home/miguel/myapp.properties
`

Here is a list with the usual properties

```
javax.persistence.jdbc.url=jdbc:postgresql://localhost:5432/mateu-mdd
###tmpurl=http://tmp
###tmpdir=/Users/miguel/tmpnginx
appname=Your Mateu-MDD app
welcome.message=Welcome to your new app
welcome.info=Please contact admin@example.com for a login account

defaultpuname=yourapp

productionMode=true

eclipselink.logging.level=WARNING
eclipselink.weaving=static
javax.persistence.jdbc.driver=org.postgresql.Driver
javax.persistence.jdbc.user=postgres
javax.persistence.jdbc.password=aa

eclipselink.ddl-generation=create-or-extend-tables
eclipselink.ddl-generation.output-mode=database
eclipselink.jdbc.uppercase-columns=true
eclipselink.jpa.uppercase-column-names=true


graphql=false

```

 



***

Continue with the manual at [other MDD frameworks](Other-MDD-frameworks).
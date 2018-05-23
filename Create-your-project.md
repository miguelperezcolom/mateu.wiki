## Create you project

To create your mateu mdd project you just have to use the provided archetype:


```
mvn archetype:generate -DarchetypeGroupId=io.mateu.archetypes \
-DarchetypeArtifactId=mdd-archetype \
-DarchetypeVersion=0.0.1
```

## Create a database

This archetype works against a postgresql database, so it must be available at

```
jdbc:postgresql://localhost:5432/mateu-mdd
```

It must accept connections from `localhost` for user `postgres` and password `aa`.


## Run your new app

Then move to the your new project directory (the artifact id you provided in the previous step)

```
cd <yourArtifactId>
```

And run

```
mvn jetty:run
```


After some seconds, your mateu mdd app will be available at http://localhost:8080

 

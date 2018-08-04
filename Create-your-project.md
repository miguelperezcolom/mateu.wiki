## Maven and Oracle JDK 8 needed

Mateu-MDD is currently using javafx for data binding so, in order to make it easy, Oracle's JDK 8 is required.

I think OpenJDK 9 is including javafx, but I need to check.

Not tested against JDK over 8.


## Create you project

To create your mateu mdd project you just have to use the provided archetype:


```
mvn archetype:generate -DarchetypeGroupId=io.mateu.archetypes \
-DarchetypeArtifactId=mdd-archetype \
-DarchetypeVersion=0.0.13
```


## The database

This archetype generates a project which uses a H2 file persisted database.

It will create the files int the form `~/<you-group-id>-<your-artifact-id>.*`

Anyway, you can change the database as explained [here](Configure-the-database)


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

You can sign in by using user **admin** and password **1**.


And that's all!


Now you have your own project and can start creating your own entities, actions and menus.

In next chapters we will go deeper to know what can Mateu-MDD do for us.

 

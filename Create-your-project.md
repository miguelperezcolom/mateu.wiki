## Maven and JDK >= 8 needed

Mateu MDD needs maven and java 8+.

I have successfully run it with java 9.

I have also successfully deployed it on Heroku.

## Create you project

To create your mateu mdd project you just have to use the provided archetype:


```
mvn archetype:generate -DarchetypeGroupId=io.mateu.archetypes \
-DarchetypeArtifactId=mdd-archetype \
-DarchetypeVersion=0.0.35
```


## The database

This archetype generates a project which uses a H2 file persisted database.

It will create the files with the format of  `~/<you-group-id>-<your-artifact-id>.*`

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


And that's all!


Now you have your own project and can start creating your own entities, actions and menus.


For deploying your app and make it publicly visible please take a look at [this chapter of the manual](Deploy-your-app).


In next chapters we will go deeper to know what can Mateu-MDD do for us.




***

Continue with the manual at [configure the database](Configure-the-database).

 

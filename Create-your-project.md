## Maven and JDK >= 11 needed

Mateu MDD needs maven and java 11+.

## Java SE, J2EE or Springboot

Mateu MDD can run in a Java SE, J2EE or SpringBoot application context.

In the following chapters we will be reviewing the Java SE use case.

## Create you project (Java SE option)

To create your mateu mdd project you just have to use the provided archetype, e.g. by issuing the following command (just copy and paste it in  your terminal or windows command line):

**mvn archetype:generate -DarchetypeGroupId=io.mateu.archetypes -DarchetypeArtifactId=mdd-archetype-se -DarchetypeVersion=0.1.3**

You will have to provide your project coordinates: group id, artifact id and version.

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

<p align="center">
  <img src="https://github.com/miguelperezcolom/mateu-mdd/blob/master/doc/images/localhost_01.png?raw=true" width="600" title="Your first run">
</p>

And that's all!


Now you have your own project and can start creating your own entities, actions, menus and views.


For deploying your app and make it publicly visible please take a look at [this chapter of the manual](Deploy-your-app).


In next chapters we will go deeper to know what can Mateu-MDD do for us.



***

Continue with the manual at [configure the database](Configure-the-database).

 

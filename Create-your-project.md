## Choose among Java SE, J2EE or Springboot

Mateu MDD can run in a Java SE, J2EE or SpringBoot application context. The main difference is that while in the SE option you would let Mateu add all the JPA related stuff, in the SpringBoot and J2EE options the JPA engine is already provided.

Along this chapter we will be reviewing how to create a Java SE web project which already includes Mateu and JPA. For Spring Boot fans please visit [Use inside Spring Boot projects](Use-inside-Spring-Boot-projects) and, if you want to use Mateu in an existing java web prject please visit [Use inside J2EE projects](Use-inside-J2EE-projects). If you want to use Mateu inside an existing java web project please visit [Use inside J2SE projects](Use-inside-J2SE-projects).

# Create your project (Java SE option)

To create your mateu mdd project you just have to use the provided archetype, e.g. by issuing the following command (just copy and paste it in  your terminal or windows command line):

`mvn archetype:generate -DarchetypeGroupId=io.mateu.archetypes -DarchetypeArtifactId=mdd-archetype-se -DarchetypeVersion=0.1.14`

You will have to provide your project coordinates: group id, artifact id and version.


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

# Configure the database

Your recently created Mateu MDD application uses JPA under the hood, so your application supports any database supported by your JPA provider. Please note that, in Mateu MDD SE archetypes, the default JPA provider is [Eclipselink](http://www.eclipse.org/eclipselink/).

The default SE archetype generates a project which uses a H2 file persisted database. It will create the files with the format of  `~/<you-group-id>-<your-artifact-id>.*`. Anyway, you can change the database to your preferred one.

One way to change the database is by providing java properties when running your app

```
mvn jetty:run -Djavax.persistence.jdbc.url=jdbc:postgresql://localhost:5432/yourdatabase
```

Remember you can specify a properties file by issuing:

```
mvn jetty:run -Dappconf=your_properties_file_path
```


Here are the postgresql database related properties:

```
javax.persistence.jdbc.url=jdbc:postgresql://localhost:5432/mateu-mdd
javax.persistence.jdbc.driver=org.postgresql.Driver
javax.persistence.jdbc.user=postgres
javax.persistence.jdbc.password=aa
```

Please note that they are not mateu-mdd related but pure jpa / eclipselink properties. 

### A different database in production

Obviously you just need to provide a different set of properties if you want to use a different database in production than the one you use during development.

While both databases are supported by your JPA provider everything should work.


In next chapters we will go deeper to know what can Mateu-MDD do for us.


***

Continue with the manual at [MDD Workflow](MDD-Workflow).

 

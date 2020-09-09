At some point you will want to deploy your app.

Deploying an app can be a huge and complicated task (if you need scaling, high availability, ...) and it is out of the scope of this manual, but I will talk about the simplest deployment case, presupposing you have no linux neither database administration knowledge.

This means deploying to cloud and using managed services.

## Remember

Mateu MDD applications generate just a war file.

You only need a servlet container (jetty, tomcat, undertow, ...) to deploy it.

TODO: añadir ejemplo de como ejecutar utilizando jetty-runner, o desde tomcat

## Deploying to Heroku

Heroku is a great cloud platform for deploying your java applications.

It is cool, easy, fast, it works very much smoothly and you can start publishing your apps for free.  
 

To deploy your app on Heroku you only need to:

1. create an account at Heroku, 
2. create an app inside Heroku and link it to you Github repository, 
3. and add a Postgresql add-on to your app (if you want to persist you JPA entities).

and that's all.

You will have you app running, with a postgresql database and a public url.

To see it in action visit this [sample app](https://artefacto.herokuapp.com/).

Here you have a [video (in Spanish)](https://youtu.be/Z482QqB4jYI) which explains the process. 



***

Continue with the manual at [monitor your app](Monitor-your-app).
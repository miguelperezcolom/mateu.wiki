At some point you will want to deploy your app.

This can be a huge and complicated task and it is out of the scope of this manual, but I will talk about the simplest deployment cases, presupposing you have no linux neither database administration knowledge.

This means deploying to cloud and using managed services.

I have already added some files to the basic Mateu MDD archetype so you can easyly deploy to Heroku, to the Google Cloud Platform or to Amazon AWS.

## Remember

Mateu MDD applications generate just a war file.

You only need a servlet container (jetty, tomcat, undertow, ...) to deploy it.

## Deploying to Heroku

To deploy your app on Heroku you only need to:

1. create an account at Heroku, 
2. create an app inside Heroku and link it to you Github repository, 
3. and add a Postgresql add-on to your app.

and that's all.

You will have you app running, with a postgresql database and a public url.

For example: [Sample Mateu MDD app running on Heroku](https://artefacto.herokuapp.com/)

Here you have a [video]() which explains the process. 

 
## Deploying to Google Cloud Platform


## Deploying to Amazon AWS

## My choice

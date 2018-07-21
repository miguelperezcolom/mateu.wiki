**Mateu-MDD** is a framework to create awesome and reliable applications from our java classes at speed of light.

It is a lightweight Model Driven Development, aka MDD.

So, you define your data model using annotated java classes (tipically JPA entities, though not only) and Mateu-MDD inspects them to create on the fly a responsive web application to maintain your data.


![MDD](https://github.com/miguelperezcolom/mateu-mdd/blob/master/doc/images/mdd01.png?raw=true)


It's not only about writing code fast, but the resultant code is bullet proof. There are no mistakes and the app works as expected. My experience is that maintenances done with mdd never fail and I live very much more calm. 

As the written code is the minimum, there do not exist places to do coding mistakes ;)


As I have invested more time in the project I realised that the main challenge of the framework is to leverage the power of Vaadin and the MDD functionality. A real application is not only about maintaining entities with CRUDs, but you need to add custom views. 

In Mateu MDD you can create you own Vaadin components and include them in your application. You can even change Mateu MDD default components by your own ones.  

Also, Mateu MDD is also an application framework which you can use to build your own applications, even for non JPA projects. 

I hope you like it ;)
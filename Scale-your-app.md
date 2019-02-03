So your application has success and you need to scale.

You should be aware of 2 points:

- scale the UI
- scale JPA



## Scale the UI

Using Vaadin has some benefits and some drawbacks.

As the UI is holded in the server side, it needs more resources, and when you need to horizontally scale the app by running it in several servers it is a little more complicated.

You should always redirect the user to the same server (where the UI is) by configuring the load balancer for sticky sessions.

I prefer a different architecture where the weight of the application relies on the client side and where the session is holded by the browser, but Vaadin's advantages are so huge that it worths the effort. 

There is a [good article](https://doc.cuba-platform.com/manual-6.9/scaling.html) about scaling a Vaadin app at the Cuba Framework manual.

## Scale the persistence layer

If you use the same entities from different servers you need to care about data synchronisation.

Fortunately this is something that your JPA provider has already solved for you.

It is basically about Level 2 cache invalidation.

When you update an entity, all other servers are notified so they know they must reload that entity.

Please read [this wiki article](https://wiki.eclipse.org/EclipseLink/Examples/JPA/CacheCoordination) to know how you can achive this with Eclipselink.  

And finally you could be interested on database replication and sharding but, as people say, this is another history ;)




***

Continue with the manual at [supported annotations list](Supported-annotations-list).



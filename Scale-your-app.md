So your application has hopefully success and you need to scale.

Using Vaadin has some benefits and some drawbacks.

As the UI is holded in the server side, it needs more resources, and when you need to horizontally scale the app by running it in several servers it is a little more complicated.

You should redirect the user to the same server (where the UI is) by configuring the load balancer.

I prefer a different architecture where the weight of the application relies on the client side and where the session is holded by the browser, but Vaadin's advantages are so huge that it worths the effort. 

There is a [good article](https://doc.cuba-platform.com/manual-6.9/scaling.html) about scaling a Vaadin app at the Cuba Framework manual.
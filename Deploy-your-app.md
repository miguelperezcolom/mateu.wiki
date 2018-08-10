At some point you will want to deploy your app.

Here you mainly have 2 options:

- use dedicated servers
- deploy to cloud


## Dedicated servers

While cloud platforms are still expensive, dedicated servers offer a good rate between service, performance and price.  

With dedicated servers (IAAS platforms) you get hardware, network, location and DDOS protection and possibly you can get new servers in minutes. 

I also sometimes need an exhaustive control on hardware. When you need high CPU, memory and IOPS I prefer dedicated servers where I know exactly what I get.   

I am using [OVH](https://www.ovh.es/) today for my personal projects and customers, and I have successfully used for [Cherry Servers](https://www.cherryservers.com/) for several years. They both offer a great service and prices.

You must have some linux knowledge, but it always worths it and, anyway, you also have to learn the managed platforms.



## Deploy to cloud

Every day there are more and better platforms to deploy our apps: Amazon, Google, Heroku, Cloud Foundry, ....

These platforms allow to deploy wars or docker images. You can also use the managed services (databases, message queues, ...) they offer.

If you have a service where requirements are highly dependant on day hours, or on week days, you could perhaps benefit from cloud rates where you pay for what you use.



## How to do it

Here you have some useful links which can be applied to Mateu MDD apps:

- [Cloud deployment explained at Spring](https://docs.spring.io/spring-boot/docs/current/reference/html/cloud-deployment.html)
- [Deployment explained at the Cuba Framework](https://doc.cuba-platform.com/manual-6.9/deployment_variants.html)

Anyway it's plenty of videos and tutorials about deploying wars, creating and deploying docker images with Kubernetes, Openshift or whatever.

## Resources consumption

> Pendiente

## Conclussion

I try to get the best of both worlds.

While I use cloud platforms and managed services for webs deployment, I also use dedicated servers to hold my applications core.

Nothing is free, and you must carefully think about performance and cost (both infrastructure and human work hours) balancing.


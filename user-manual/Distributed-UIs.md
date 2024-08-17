One of the strengths of Mateu is the ability to build distributed UIs. That means that we can define different parts of our UI in different micro services so the endpoints used to build the UI are defined and served from the micro service where it belongs to.

This matches exceedingly with the micro services approach, as each team can manage the e2e experience for the features the team is in charge of. We do not have a team in charge of the whole UI but, instead, the UI responsibility is spread among all the teams each one contributing to the UI with the parts related to their knowledge area.

Remember that with Mateu you have a web component in the frontend which comsumes a simple rest api. That simple api is designed so we can easily route the calls to different microservices according to the path of the rest api call. In the backend side your Mateu UI is just a simple api implementor, possibly using different tech stacks.

The usual picture is the following:

<p align="center"><img src="images/distributed_1.svg" width="600"/></p>

So, the api calls issued by the web component in the frontend reach a gateway which, in turn, proxies and routes the calls to the right micro service.

## Single sign on

Please notice that you can also build different UIs with different urls and let the user seamlessly navigate between them by making them all use the same IAM.
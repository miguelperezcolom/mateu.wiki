Here we will review the architecture and nice to know things regarding the frontend component included with Mateu.

## General arch overview

This is the general architecture for the frontend stuff:

<p align="center"><img src="images/frontend.png?raw=true" width="800"/></p>

Diagram explanation:

1. events bubble up from components after user actions (e.g. click, type, ...)
2. the mediator calls the service
3. the service (orchestrator) calls commands 
4. the command modifies the state and stores it
5. the state is retrieved from the store by queries
6. the service uses the queries to retrieve the state
7. the service posts the new state using the upstream
8. the state goes to the mediator through the upstream
9. the mediator propagates the state down to the components by prop drilling

I'd say that this flow reminds me a lot the good old web flow (send a request, paint the response) but instead of html we are using json and our web components are responsible of transforming it to html tags.

We have indeed 2 applications following that architecture: `ui` and `journey`.

### UI app

This application is responsible for managing the menu and is the container for the journey. This app has only 2 commands:

- create journey
- load UI


### Journey app 

This applications is responsible for managing a journey, and is the container for the views. This app has only 4 commands:

- start journey
- call action
- go back
- go to index

and 2 queries:

- get journey
- get step



## Main components

Let's check the main components of our frontend:

- `mateu-ui` displays the menu and is the container for the journey
- `journey-starter` manages the journey life-cycle and is the container for the current journey step  

Please notice you can embed those components in any html page, even Jamstack apps built with React, Vue or Angular. For an example of how to do it have a look at https://github.com/miguelperezcolom/mateu/wiki/Micro-frontends

## Design system

Mateu uses the components from the [Vaadin design system](https://vaadin.com/design-system), even though I plan to add support for other design systems (e.g. [SAP's UI5](https://github.com/SAP/ui5-webcomponents) or [Oracle's Redwood](https://www.oracle.com/webfolder/technetwork/jet/jsdocs/CustomElementOverview.html)).



 
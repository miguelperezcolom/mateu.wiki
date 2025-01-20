Here we will review the architecture and nice to know things regarding the frontend component included with Mateu.

## General arch overview

This is the general architecture for the frontend stuff:

<p align="center"><img src="images/frontend-0.png?raw=true" width="800"/></p>

Diagram explanation:

1. events bubble up from components after user actions (e.g. click, type, ...)
2. the mediator calls the service
3. the service (orchestrator) calls the backend api 
4. the service puts the UI increment and commands to the upstream 
5. the mediator propagates the state down to the components by prop drilling

I'd say that this flow reminds me a lot the good old web flow (send a request, paint the response) but instead of html we are using json and our web components are responsible of transforming it to html tags.

We have indeed 2 applications following that architecture: `ui` and `ux`. This `ui` application is responsible for managing the menu and is the container for the journey. The `ux` application is responsible for managing a journey, and is the container for the views.

### Main components

Let's check the main components of our frontend:

- `mateu-ui` displays the menu and is the container for the journeys
- `mateu-ux` manages the journey life-cycle and is the container for the current journey step  

Please notice you can embed those components in any html page, even Jamstack apps (e.g. SPAs) built with React, Vue or Angular. For an example of how to do it have a look at https://github.com/miguelperezcolom/mateu/wiki/Micro-frontends

## UI Increments

TBD

## Rules

TBD

## Design system

Mateu uses the components from the [Vaadin design system](https://vaadin.com/design-system), even though I plan to add support for other design systems (e.g. [SAP's UI5](https://github.com/SAP/ui5-webcomponents) or [Oracle's Redwood](https://www.oracle.com/webfolder/technetwork/jet/jsdocs/CustomElementOverview.html)).



 
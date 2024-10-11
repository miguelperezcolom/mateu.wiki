> **IMPORTANT NOTE: To be rewritten**

Here we will review the architecture and nice to know things regarding the frontend component included with Mateu.

## General arch overview

This is the general architecture for the frontend stuff:

<p align="center"><img src="images/frontend-0.png?raw=true" width="800"/></p>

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

and 1 query:

- get ui


## Main components

Let's check the main components of our frontend:

- `mateu-ui` displays the menu and is the container for the journey
- `journey-starter` manages the journey life-cycle and is the container for the current journey step  

Please notice you can embed those components in any html page, even Jamstack apps (e.g. SPAs) built with React, Vue or Angular. For an example of how to do it have a look at https://github.com/miguelperezcolom/mateu/wiki/Micro-frontends

### The journey paradigm implementation

We need to support 2 kind of backends: stateless and stateful. Stateless backends include the Java and .Net adapters, while the workflow engine (e.g. Camunda) adapters are stateful.

Supporting stateful backends is easy: we just need to send requests and get the view state back and paint it. The backend manages the state so we do not need to worry about it.

Supporting stateless backends is a little more tricky, as that means that we need to store the view state in the client side and, also, we need to send it to the backend in every request.

We can easily understand that the stateful backends as a use case of the stateless flow, so we will always design the frontend to support stateless backends. The stateful backends will simply ignore the state they receive from the backend.

#### Lanes

In the frontend we need to manage different lanes: a main lane and lanes on top which are created when a modal or a drawer are opened and the flow continues there. Those lanes are supported in the frontend by adding new `<journey-starter>` elements, pointing to the same journey. 

<p align="center"><img src="images/frontend-lanes-0.png?raw=true" width="400"/></p>

Also, we need to manage what happens when a lane is closed. We do that by adding special return types like `Goback` and the `HasCallback` interface. The lane is closed by either the action of the user clicking the close button or by running an action which returns a `Goback` object. At the first case the lane simply disappears (TBC if we reload the journey) and for the second case the callback is called.

#### Targets

A special use case is when we want an action initiated from a view component to update one or more view parts. We can do it by specifying a target for our action and a mode. The target is used to say where we want the action result to be shown while the mode is used to state if we want to replace that slot content or, instead, append it to either the beginning or to the end of that slot.

TBD: consider an event based approach.

#### Layouts

Our views can be composed of more than one component, and those components can be presented using different layouts. Also, we can compose different layouts.

At the moment we are only gonna support vertical and horizontal layouts.

The big problem: how do we decide it that's a form or a container and how can we prevent mixing them?

The solution: for layouts (e.g. classes implementing the `VerticalLayout` or teh `HorizontalLayout` interfaces or classes containing fields annotated with `@Left` or `@Right`) we interpret every field as a form / card.

Please notice that if we have huge layout requirements we can use another solution (e.g. an SSG generated website, or a CMS like Wordpress) and embed our UIs there, leaving to the container the responsibility or managing the layout and the content around. 

#### Async

`Callable` and `Mono` (and potentially `Flux` inferred as a list of components) fields are interpreted as async components unless annotated with `@Button` or `@Action`. We need to implement a `<async-content>` web component to handle it.

Also, we can use `Journey` fields.

## Design system

Mateu uses the components from the [Vaadin design system](https://vaadin.com/design-system), even though I plan to add support for other design systems (e.g. [SAP's UI5](https://github.com/SAP/ui5-webcomponents) or [Oracle's Redwood](https://www.oracle.com/webfolder/technetwork/jet/jsdocs/CustomElementOverview.html)).



 
Here we are gonna review the flow in the java side of Mateu.

## Code generation

Mateu is generating 3 classes for any class `XX` annotated with `@MateuUI`:

- `XXConfig`: a spring boot configuration for adding Mateu packages to spring boot class scanning
- `XXController`: a controller for serving a `index.html` file at the path specified in the `@MateuUI` annotation
- `XXMateuController`: a controller for serving the rest API which is the core of Mateu

<p align="center"><img src="https://github.com/miguelperezcolom/mateu-mdd/blob/master/doc/images/mateu-java-flow-0-1.png?raw=true" width="700"/></p>

This is how it looks in your project:

<p align="center"><img src="https://github.com/miguelperezcolom/mateu-mdd/blob/master/doc/images/mateu-java-flow-0-2.png?raw=true" width="300"/></p>

## The journey starts

So, the user asks for the url as stated in the `@MateuUI` annotation.

<p align="center"><img src="https://github.com/miguelperezcolom/mateu-mdd/blob/master/doc/images/mateu-java-flow-0-3.png?raw=true" width="300"/></p>

That will go to the `HelloController` (remember, it's generated from our `Hello` class) which will serve the html, which includes the frontend component of Mateu which, in the end, is painting things in the browser and sending the user actions (e.g. clicks) to the Mateu API.

Once the component is loaded in the browser it will start asking the API for what to paint, according the following sequence:

<p align="center"><img src="https://github.com/miguelperezcolom/mateu-mdd/blob/master/doc/images/mateu-java-flow-0-17.png?raw=true" width="500"/></p>

There is an obvious performance improvement pending in that sequence, as we could merge the POST (create journey and run action) call and the subsequent calls (get journey and get step) in the same call. So, 1 http call instead of 3.

## The API calls

So, we have several endpoints / flows:

- get ui (GET)
- create journey (POST)
- get journey (GET)
- get step (GET)
- run action (POST)

POST requests make changes in the journeys, while GET requests only read data. Let's look at them in detail but, before, let's make clear how the requests arrive to Mateu's code:

<p align="center"><img src="https://github.com/miguelperezcolom/mateu-mdd/blob/master/doc/images/mateu-java-flow-0-7.png?raw=true" width="400"/></p>

So, the generated controller translates the http request to the `MateuService` class. From now we will look at the flow starting at `MateuService`. We will leave the remote UI thing out for the sake of simplicity.

It is important to understand that `MateuService` is a simply orchestrator which calls command and queries. While commands create or update journeys and steps, queries only read them in order to send the json to the frontend component in the browser.

<p align="center"><img src="https://github.com/miguelperezcolom/mateu-mdd/blob/master/doc/images/mateu-java-flow-0-21.png?raw=true" width="600"/></p>

Commands use to follow always the same pseudocode:

- create target class instance (retrieving the step from the store if needed, being the journey store service responsible of creating the instance)
- fill it with data from request body
- call any method if necessary
- create and store a new step (view) from the result of the method call, or update the current step and store it

When storing and restoring from the store the step is serialized and deserialized. 

#### The journey store

The journey store is used to keep the state among calls to the api. The micro service is stateless so we need to store the journey somewhere if we want to manage calls referred to the same journey. 

The default journey store implementation will keep the journey in the micro service memory (so you can only have 1 micro service instance or set sticky sessions so the user always goes to the same micro service instance) but there is another implementation which stores the journeys in the database using JPA. I still have pending a development to store the journey in the client which, I think, could be a better solution.

The journey stores the dtos for the views (the json which travel to the browser), and also stores the class name and the data required for recreating an instance of the object which we used to infer the view. As per today too much responsibility lives in the journey store and this is something that I will surely change, so only the class name and the data will be stored here and, if I want to cache the dtos, I would use another thing. 

### Get ui

This endpoint retrieves the menu definition, and the header. It also returns the default journey type id (the journey type for the home view).

<p align="center"><img src="https://github.com/miguelperezcolom/mateu-mdd/blob/master/doc/images/mateu-java-flow-0-9.png?raw=true" width="300"/></p>

The UIMapper is the main actor here. The UIMapper receives as parameter the UI class name, and it creates a new instance and uses java reflection to look for the menu options and sets it as the class for inferring the home page:

`ui.setHomeJourneyTypeId(uiInstance.getClass().getName());`

### Create journey

This endpoint creates a journey from a journey type id. In our case the journey type id is the id of the menu option which, typically, if the name of the field used to define the menu option.

<p align="center"><img src="https://github.com/miguelperezcolom/mateu-mdd/blob/master/doc/images/mateu-java-flow-0-10.png?raw=true" width="300"/></p>

This command basically creates a `JourneyContainer` instance and stores it in the `JourneyStore`. The journey container contains at this point only the first step of the journey.

This is the structure of a `JourneyContainer`:

<p align="center"><img src="https://github.com/miguelperezcolom/mateu-mdd/blob/master/doc/images/mateu-java-flow-0-14.png?raw=true" width="500"/></p>

Please notice the `Data` component is just a `Map<String, Object>`, even though we represent it as a class for clarity sake.

#### Form

A `Form` contains the structure/metadata for building a form.

<p align="center"><img src="https://github.com/miguelperezcolom/mateu-mdd/blob/master/doc/images/mateu-java-flow-0-15.png?raw=true" width="500"/></p>

A class is by default translated to a `Form`, where the fields are inferred from the class fields and the actions are inferred from the class methods (the ones that are annotated with `@Action` or `@MainAction`).

#### Crud

A `Crud` is used for store the definition of a crud or listing. 

<p align="center"><img src="https://github.com/miguelperezcolom/mateu-mdd/blob/master/doc/images/mateu-java-flow-0-16.png?raw=true" width="500"/></p>
 
This is the translation for any class implementing the `Crud<SearchForm, Row>` interface. Please notice the `Crud<SearchForm, Row>` interface will force you to implement the following methods:

```java
public class MyCrud implements Crud<MySearchForm, MyRow> {
    @Override
    public Flux<MyRow> fetchRows(MySearchForm filters, 
                                 List<SortCriteria> sortOrders, 
                                 int offset, 
                                 int limit) throws Throwable {
        return null;
    }

    @Override
    public Mono<Long> fetchCount(MySearchForm filters) throws Throwable {
        return null;
    }
}
```

### Get journey

This endpoint creates return the status from a journey id. The status is basically used to know the id of the current step.

<p align="center"><img src="https://github.com/miguelperezcolom/mateu-mdd/blob/master/doc/images/mateu-java-flow-0-18.png?raw=true" width="400"/></p>

### Get step

This endpoint returns the view definition and data for a step from a journey id and step id. The step is what is actually painted in the browser.

<p align="center"><img src="https://github.com/miguelperezcolom/mateu-mdd/blob/master/doc/images/mateu-java-flow-0-19.png?raw=true" width="400"/></p>

### Run action

This endpoint runs an action for a step from a journey id, step id and action id. There is no return value for this endpoint, other than a 200.

<p align="center"><img src="https://github.com/miguelperezcolom/mateu-mdd/blob/master/doc/images/mateu-java-flow-0-20.png?raw=true" width="800"/></p>

## Conclusion

The backend side of Mateu is just about implementing the api. This backend connects the api calls to plain java objects which are instantiated as needed and, at some point, infers the views (the json which will travel back to the frontend) using java reflection.

There is a little mess with the journey store and some pending improvements but, overall, it works.

















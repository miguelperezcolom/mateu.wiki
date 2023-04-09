Mateu simply infers the UI views from the java objects **at runtime**. Every time you ask for an url Mateu looks for the corresponding java object, inspects it using java reflection, and creates the view. The reason for using java reflection instead of meta programming with annotation processing is because it allows us not to access at compile time to all of the entities and classes we are going to navigate through. By using java reflection we can create the uis on the fly, while the performance keeps all right.

Mateu uses **annotation processors** only for the `@MateuUI` annotation, in order to generate the controller and associate it to a path.

### The architecture of Mateu

Mateu decouples the frontend and the backend side by using a simple API. Therefore we can seamlessly use different frontend and backend implementations together. E.g. we can use the frontend component against a UI defined with Mateu or against a Camunda workflow engine. We can even create a .Net implementation of that API in order to define our UIS using C#.




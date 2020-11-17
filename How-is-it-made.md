Mateu simply infers the UI views from the java objects **at runtime**. Every time you ask for an url Mateu looks for the corresponding java object, inspects it using java reflection, and creates the view. The reason for using java reflection instead of meta programming with annotation processing is because it allows us not to access at compile time to all of the entities and classes we are going to navigate through. By using java reflection we can create the uis on the fly, while the performance keeps all right.

Besides using **java reflection**, Mateu creates some classes (e.g. for cruds filters) at runtime using the library **javassist** so he can reuse the same reflection based inference code. Obviously Mateu tries to cache as much work as possible in order to keep a good performance.

Besides infering components, Mateu also uses java reflection for creating the JPQL queries which support the cruds. Also **annotation processors** are used for several annotations, so some code is generated during compile time.

When it comes to effectively create the views, Mateu uses plain **Vaadin 8** components, and I must say it runs quite smoothly. Also, this approach enables Mateu extension points so we can add our own custom Vaadin components and/or themes, or get them from any addon available in the Vaadin Directory.

In order to support **Springboot**, **j2ee**, **quarkus** and **j2se** different classes are provided and/or generated using annotation processors in order to make things work on each platform.

Giving support to so many platforms, and making it ready for migration to Vaadin 14 makes this a bit complicated. This is a quick view of the projects involved in building Mateu:

![](https://github.com/miguelperezcolom/mateu-mdd/blob/master/doc/images/dependencias-mateu.svg?raw=true)


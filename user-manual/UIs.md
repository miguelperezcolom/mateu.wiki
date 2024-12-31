The UI is the main thing you create using Mateu, even though sometimes the creation of the UI is transparent for you. A UI in Mateu is basically a header and a main area which shows up under some url and which can contain any view element.

You create UIs by annotating any class with the `@MateuUI` annotation, and the only mandatory parameter is the route (`path` attribute in the annotation) for your UI.

The header is optional and contains the app title, an icon to open the app list, a menu bar and a list of widgets. If none of them have been declared then the header is not painted.

E.g. the following code:

> TBD class annotated with @MateuUI

Becomes:

> TBD screenshot

Please notice that any UI you create using Mateu is indeed a micro frontend that you can embed anywhere.
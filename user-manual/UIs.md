The UI is the main thing you create using Mateu. It is basically a header and a main area which can contain any view element.

You create UIs by annotating any class with the `@MateuUI` annotation, and the only mandatory parameter is the route (`path`) for your UI.

The header is optional and contains the app title, an icon to open the app list, a menu bar and a list of widgets. If none of them has been declared then the header is not painted.

E.g. the following code:

> TBD class annotated with @MateuUI

Becomes:

> TBD screenshot
I have done my best with Mateu UIs to provide the best user experience (UX) possible. In order to explain the information architecture (IA) for Mateu UIs I will start by providing a navigation map of the resulting site.

todo: aquí el mapa

As you can see, the first level is about authentication. This level is **optional** and is only visible if you have marked your UI as "authentication required".

Below this authentication level you will first find the area level. This level is also **optional** and is only visible if you have declared areas in your UI, tipically because your UI covers different functional areas. Each area has its own menu.

Below the area level you find the menu level, where you basically have a menu at the left side of the screen. The menu is a hierachic one, with the chance to create so many submenus as you need.

Each of the menu options can do several things:

- open a crud
- call a java method, asking for parameter values if required, and present the result
- open an editor

todo: terminar...



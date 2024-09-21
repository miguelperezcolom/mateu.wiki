Once the user sees the UI he/she can trigger any logic by initiating an Action. 
An action is visible for the user as a Button in the UI.

With Mateu you declare an action by annotating a method with one annotation (`@Action`, `@MainAction` or `@button`).
That paints a button in the UI and, when the user clicks that button, in the server side an object is created and populated and the method is called.


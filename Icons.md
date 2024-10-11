Mateu supports a set of icons which can be used in menu options, buttons or as any other fields in forms.

They can be included in your UI by using the [Icon](https://github.com/miguelperezcolom/mateu/blob/master/backend/core/src/main/java/io/mateu/core/domain/uidefinition/core/interfaces/Icon.java) enum.

You have an `icon` parameter in the `@MenuOption`, `@Submenu`, `@Action`, `@MainAction` and `@Button` annotations.

If you include an icon field in your form you will see a dropdown to let the user choose one Icon value. If you annotate it with `@Icon` the icon itself will be shown and you will be able to annotate it with `@CallActionOnClick` to run a form action when the user clicks on it.
When using Mateu you create the main menu of the application by annotating fields of your UI class with `@Menuoption` and `@Submenu`.

E.g. the following code:

```java
public class DemoApp {

  @Submenu private FormsSubmenu forms;

  @Submenu private CollectionsSubmenu collections;

  @Submenu private RefsSubmenu refs;

  @Submenu private CrudsSubmenu cruds;

  @Submenu private ActionsSubmenu actions;

  @Submenu private LayoutsSubmenu layouts;

  @Submenu private UtilSubmenu util;

  @Submenu private UseCasesSubmenu useCases;

  @MenuOption @Private private BasicFieldsForm eyesOnly;

}

```

generates the following menu:

<p align="center"><img src="images/menu1.png?raw=true" width="900"/></p>

The nested menu is created using the `@Submenu` annotation. E.g.:

```java
public class CrudsSubmenu {

    @MenuOption private ProgrammingLanguages programmingLanguages;

    @MenuOption
    private JpaCrud<City> cities =
            new JpaCrud<City>() {
                //...
            };

    @Submenu("NFL")
    private NFLSubmenu nfl;

    @Submenu("Star Wars")
    private SWSubmenu sw;

    @MenuOption private BrokenCrud brokenCrud;

}

public class SWSubmenu {

    @MenuOption
    @Caption("Star Wars Characters")
    private JpaCrud<SWCharacter> characters =
            new JpaCrud<SWCharacter>() {
                // ...
            };

    @MenuOption
    @Caption("Star Wars Films")
    private JpaCrud<SWFilm> films =
            new JpaCrud<SWFilm>() {
                // ...
            };

    @MenuOption
    @Caption("Star Wars Starships")
    private JpaCrud<SWStarship> starships;

    @MenuOption
    @Caption("Star Wars Species")
    private JpaCrud<SWSpecie> species;
}

```
Will generate the following menu:

<p align="center"><img src="images/menu2.png?raw=true" width="500"/></p>


You can nest any number of menu levels.
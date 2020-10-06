Some times the UI content must change according to user actions, or depending on field values. For example, we can show or hide fields depending on one field value. Or the options of a dropbox or radio buttons could change accordingly to other field value. We could also need to change the color of some content, or enable or disable buttons when a field value changes.

### @VisibleIf

You can annotate any field or method with the `@VisibleIf` annotation. This annotation accepts a string as parameter, which will be evaluated (after any value change) as a **javascript** sentence in order to guess if a field should be visible or not.

Here you have an example:

```java

@MateuMDDEntity
public class Student extends Person {

    boolean scholarshipped;

    @VisibleIf("$this.scholarshipped")
    String scholarship;

}

```

Please note that you can use `$this` to reference the object which is edited, and that you can not only reference values but **also call your java methods from the javascript code**.

### @EnabledIf

The `@EnabledIf` annotation can be used exactly as the `@VisibleIf`, but it enables or disables components instead of making them visible or not.

### @Css

The `@Css` annotation can be used exactly as the `@VisibleIf`, but it is used to guess which css classes must be applied to the component. Remember you can define your own css classes by using your own [theme](Themes).

### @DependsOn

The `@DependsOn` annotation is used in conjunction with the `get<FieldName>DataProvider()` method to update the list of possible values after some other field change (e.g. for nested dropdowns). Here you can see an example:

```java

@MateuMDDEntity
public class Grade {

    transient private Classroom classroom;

    @ManyToOne@NotNull
    private Student student;

    @DependsOn("classroom")
    public DataProvider getStudentDataProvider() {
        // only accept students of the selected classroom
        return new ListDataProvider(classroom != null?classroom.students: List.of());
    }

}

```


***

Continue with the manual at [styling](Styling).
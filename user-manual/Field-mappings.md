Mateu infers the UI element from the java fields inside a class.

So a `String` fields maps to an input element in the UI, an `int` field maps to an input element which only allows integers,
a `boolean` field maps to a checkbox, and an enum field maps to a radio button and so on.

This is the list of supported field types:

| Field type                      | Painted as                              | Comments                                                                                         |
|---------------------------------|-----------------------------------------|--------------------------------------------------------------------------------------------------|
| String                          | Text field                              |                                                                                                  |
| int, Integer                    | Number field                            |                                                                                                  | 
| float, Float                    | Number field                            |                                                                                                  | 
| double, Double                  | Number field                            |                                                                                                  | 
| boolean, Boolean                | Checkbox                                | Can paint a radio button or toggle by annotating the field with `@UseRadioButtons` and `@Toggle` | 
| Arrays of basic types           | Text field                              | Values are separated by commas                                                                   | 
| Collections of basic types      | Text field                              | Values are separated by commas                                                                   | 
| Arrays and collections of enums | Check boxes                             |                                                                                                  | 
| Arrays of objects               | Table                                   |                                                                                                  | 
| Collections of objects          | Table                                   |                                                                                                  | 
| Maps                            | Not supported                           |                                                                                                  | 
| Any object                      | Read only showing the `toString` result | Use a button to open an editor                                                                   |  


The field label is inferred from the field name so, for a field named `yourBirthDate`, Mateu will create a label saying `Your birth date`. You can always set an specific value by using the `@Caption` annotation.

## Validations

Mateu looks for JSR-380 javax standard validation annotations to set validations. The validation happens both at client and at server side, even though not all of them are supported at client side. 

This is the list of client side supported validations:

- `@NotNull`, `@NotEmpty`
- `@Min`, `@Max`
- `@Pattern`

## Which fields are visible in the UI

Mateu does not infer a UI component for every field. If the field is final, transient, if it is injected with `@Autowired`or if the field is annotated with `@Ignored` Mateu will ignore them.

## Change the default behavior

As we have seen Mateu does his best to infer the UI from our java code. However, some times we need to change the default behavior for adjusting the UI.

One common thing we usually want to do is to change the default label for a field. We can do that by annotating our field with the `@Caption`.

Boolean values can be represented with a checkbox but they can also be painted as a radio button or as a toggle in the UI. For doing that we can just annotate our boolean field with `@UseRadioButtons` or `@Toggle`. You cal also a rich text editor for your String fields by annotating them with `@RichText`.

For limiting the number of possible values that the user can enter for an String, int or double field we can use the `@ValuesProviderMethod` annotation and provide the name of a method returning `List<Value>` in the same form class. We can also annotate our field with `@ValuesProvider` and provide a class implementing the `ValuesListProvider` interface.

We also have several annotations for changing the layout of our form: `@SameLine`, `@Section`, `@FieldGroup`, `@Tab`, ...

Please visit [https://github.com/miguelperezcolom/mateu/tree/master/demo](https://github.com/miguelperezcolom/mateu/tree/master/demo) for a complete reference.



 
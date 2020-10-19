In this chapter we will see all of the use cases for UI component inference from our java code.

## Default component inference

<table>
  <tr><th>Java code</th><th>UI component</th></tr>
  <tr><td colspan="2"><h3>00. UI</h3></td></tr>
  <tr><td><b>App</b>. E.g.<code language="java">@MateuUI(path="") public class ComplexUI {}</code></td><td><p align="center"><img src="https://github.com/miguelperezcolom/mateu-mdd/blob/master/doc/images/field15.png?raw=true" width="389"></p></td></tr>
  <tr><td><b>Form</b>. E.g.<code language="java">@MateuUI(path="/form") public class SimpleForm {}</code></td><td><p align="center"><img src="https://github.com/miguelperezcolom/mateu-mdd/blob/master/doc/images/field17.png?raw=true" width="389"></p></td></tr>
  <tr><td><b>Class field</b>. E.g.<code language="java">Class students = Student.class</code></td><td><p align="center"><img src="https://github.com/miguelperezcolom/mateu-mdd/blob/master/doc/images/field16.png?raw=true" width="389"></p></td></tr>
  <tr><td colspan="2"><h3>01. Basic fields</h3></td></tr>
  <tr><td><b>String field</b>. E.g.<code language="java">String name</code></td><td><p align="center"><img src="https://github.com/miguelperezcolom/mateu-mdd/blob/master/doc/images/field01.png?raw=true" width="389"></p></td></tr>
  <tr><td><b>@TextArea String field</b>. E.g.<code language="java">@TextArea String commentOnClassification</code></td><td><p align="center"><img src="https://github.com/miguelperezcolom/mateu-mdd/blob/master/doc/images/field07.png?raw=true" width="434"></p></td></tr>
  <tr><td><b>int | long | float | double field</b>. E.g. <code language="java">double total</code></td><td><p align="center"><img src="https://github.com/miguelperezcolom/mateu-mdd/blob/master/doc/images/field02.png?raw=true" width="118"></p></td></tr>
  <tr><td><b>Integer | Long | Float | Double field</b>. E.g. <code language="java">Integer maximumAllowedRatio</code></td><td><p align="center"><img src="https://github.com/miguelperezcolom/mateu-mdd/blob/master/doc/images/field13.png?raw=true" width="155"></p></td></tr>
  <tr><td><b>boolean | Boolean field</b>. E.g. <code language="java">boolean parentsAuthorization</code></td><td><p align="center"><img src="https://github.com/miguelperezcolom/mateu-mdd/blob/master/doc/images/field04.png?raw=true" width="155"></p></td></tr>
  <tr><td><b>Enumeration field</b>. E.g. <code language="java">GradeValue averageGrade</code></td><td><p align="center"><img src="https://github.com/miguelperezcolom/mateu-mdd/blob/master/doc/images/field05.png?raw=true" width="170"></p></td></tr>
  <tr><td><b>File field</b>. E.g. <code language="java">File attachment</code></td><td><p align="center"><img src="https://github.com/miguelperezcolom/mateu-mdd/blob/master/doc/images/field18.png?raw=true" width="265"></p></td></tr>

  <tr><td colspan="2"><h3>02. Reference fields</h3></td></tr>
  <tr><td><b>One to one</b>. E.g. <code language="java"></code></td><td><p align="center"><img src="https://github.com/miguelperezcolom/mateu-mdd/blob/master/doc/images/field06.png?raw=true" width="226"></p>
<h5>Behavior</h5>
<table>
<tr><td>@UseIdToSelect</td><td></td></tr>
<tr><td>@UseRadioButtons</td><td></td></tr>
</table>

</td></tr>
  <tr><td><b>Many to one</b>. E.g. <code language="java"></code></td><td><p align="center"><img src="https://github.com/miguelperezcolom/mateu-mdd/blob/master/doc/images/field05.png?raw=true" width="170"></p></td></tr>

  <tr><td colspan="2"><h3>03. Collection fields</h3></td></tr>
  <tr><td><b>Array field</b>. E.g. <code language="java">String[] aliases</code></td><td><p align="center"><img src="https://github.com/miguelperezcolom/mateu-mdd/blob/master/doc/images/field10.png?raw=true" width="155"></p></td></tr>
  <tr><td><b>Primitive array field</b>. E.g. <code language="java">int[] ages</code></td><td><p align="center"><img src="https://github.com/miguelperezcolom/mateu-mdd/blob/master/doc/images/field11.png?raw=true" width="175"></p></td></tr>
  <tr><td><b>boolean[] field</b>. E.g. <code language="java">boolean[] officeDays</code></td><td><p align="center"><img src="https://github.com/miguelperezcolom/mateu-mdd/blob/master/doc/images/field14.png?raw=true" width="109"></p></td></tr>


  <tr><td><b>Collection fields</b>. E.g. <code language="java"></code></td><td><p align="center"><img src="https://github.com/miguelperezcolom/mateu-mdd/blob/master/doc/images/field12.png?raw=true" width="566"></p><p align="center"><img src="https://github.com/miguelperezcolom/mateu-mdd/blob/master/doc/images/field19.png?raw=true" width="223"></p></td></tr>
  <tr><td><b>Map fields</b>. E.g. <code language="java"></code></td><td><p align="center"><img src="https://github.com/miguelperezcolom/mateu-mdd/blob/master/doc/images/field08.png?raw=true" width="566"></p></td></tr>
</table>

## Limit possible values

You can limit the possible values for any reference field, like below:

```java

    private Student student;

    public DataProvider getStudentDataProvider() {
        return new ListDataProvider(
             // get a list of students from wherever
          );
    }

```

## Change inference

You can change the default behavior of the fields with annotations like `@Help`, `@Output` and simmilar. You can check the full list of annotations [here](Supported-annotations-list).

### Change default component

You can change the default Vaadin component for any field. Just check [Vaadin components](Custom-Vaadin-components).
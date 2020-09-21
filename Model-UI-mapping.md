In this chapter we will see all of the use cases for UI component inference from our java code.

## Default component inference

<table>
  <tr><th>Java code</th><th>UI component</th></tr>

<!--

  <tr><td><p align="center"><img src="https://github.com/miguelperezcolom/mateu-mdd/blob/master/doc/images/myui.png?raw=true" width="500"/></p></td><td><p align="center"><img src="https://github.com/miguelperezcolom/mateu-mdd/blob/master/doc/images/myui.png?raw=true" width="500"/></p></td></tr>
  <tr><td><code language="java">String name</code></td><td><p align="center"><img src="https://github.com/miguelperezcolom/mateu-mdd/blob/master/doc/images/ui002.png?raw=true"/></p></td></tr>
  <tr><td><code></code></td><td><p align="center"><img src="https://github.com/miguelperezcolom/mateu-mdd/blob/master/doc/images/.png?raw=true" width="300"/></p></td></tr>

-->

  <tr><td colspan="2"><h3>01. Basic fields</h3></td></tr>
  <tr><td><b>String field</b>. E.g.<code language="java">String name</code></td><td>___</td></tr>
  <tr><td><b>int | long | float | double field</b>. E.g. <code language="java">int age</code></td><td>___</td></tr>
  <tr><td><b>Integer | Long | Float | Double field</b>. E.g. <code language="java">Double value</code></td><td>___</td></tr>
  <tr><td><b>boolean | Boolean field</b>. E.g. <code language="java">boolean scholarshipped</code></td><td>___</td></tr>

  <tr><td colspan="2"><h5>Limit possible values</h5>
dedw wed wed wed  wed wed
</td></tr>


  <tr><td colspan="2"><h3>02. Reference fields</h3></td></tr>
  <tr><td><b>One to one</b>. E.g. <code language="java"></code></td><td>___
<h5>Directionality</h5>
<table>
<tr><td>Unidirectional</td><td></td></tr>
<tr><td>Bidirectional</td><td></td></tr>
<tr><td>Cascade</td><td></td></tr>
</table>
<h5>Behavior</h5>
<table>
<tr><td>@UseIdToSelect</td><td></td></tr>
<tr><td>@UseRadioButtons</td><td></td></tr>
</table>

</td></tr>
  <tr><td><b>Many to one</b>. E.g. <code language="java"></code></td><td>___</td></tr>
  <tr><td><b></b>. E.g. <code language="java"></code></td><td>___</td></tr>
  <tr><td><b></b>. E.g. <code language="java"></code></td><td>___</td></tr>

  <tr><td colspan="2"><h3>03. Collection fields</h3></td></tr>
  <tr><td><b>Array field</b>. E.g. <code language="java">String[] aliases</code></td><td>___</td></tr>
  <tr><td><b>Primitive array field</b>. E.g. <code language="java">int[] aliases</code></td><td>___</td></tr>
  <tr><td><b>boolean[] field</b>. E.g. <code language="java">boolean[] weekdaysApplication</code></td><td>___</td></tr>


  <tr><td><b>Collection fields</b>. E.g. <code language="java"></code></td><td>___</td></tr>
  <tr><td><b>List fields</b>. E.g. <code language="java"></code></td><td>___</td></tr>
  <tr><td><b>Set fields</b>. E.g. <code language="java"></code></td><td>___</td></tr>
  <tr><td><b>Map fields</b>. E.g. <code language="java"></code></td><td>___</td></tr>
  <tr><td><b></b>. E.g. <code language="java"></code></td><td>___</td></tr>

  <tr><td><b>One to many</b>. E.g. <code language="java"></code></td><td>___</td></tr>
  <tr><td><b>Many to many</b>. E.g. <code language="java"></code></td><td>___</td></tr>

  <tr><td><b></b>. E.g. <code language="java"></code></td><td>___</td></tr>
  <tr><td><b></b>. E.g. <code language="java"></code></td><td>___</td></tr>
  <tr><td><b></b>. E.g. <code language="java"></code></td><td>___</td></tr>

</table>


## Change default component

A nivel de clase y a nivel de UI
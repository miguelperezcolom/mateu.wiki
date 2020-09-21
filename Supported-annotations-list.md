Mateu MDD looks at annotations to know how to show your model.

There are three groups of annotations supported:

- Mateu MDD propietary annotations
- javax-validation annotations
- JPA annotations

# Propietary annotations list


<table>
  <tr><th>Annotation</th><th>Description</th></tr>

  <tr><td colspan="2"><h4>UI</h4></td></tr>
  <tr><td><code language="java"><b>@Action</b></code></td><td>___</td></tr>

  <tr><td colspan="2"><h4>Behavior</h4></td></tr>
  <tr><td><pre><code language="java"><b>@VisibleIf("$this.age > 18")</b>
String creditCadNumber;</code></pre></td><td>___</td></tr>
  <tr><td><code language="java"></code></td><td>___</td></tr>


</table>


# Validation supported annotations

Mateu MDD adds the hibernate-validator dependency so the javax-validation api is supported.

The `@NotNull` and `@NotEmpty` annotations are specially treated by Mateu MDD as they make a required indicator visible for these fields.

# JPA supported annotations

`@ManyToOne`, `@OneToMany`, `@ManyToMany` relationships are handled in an special way by Mateu MDD. So, `@ManyToOne` fields are shown as a combobox, and `@OneToMany` and `@ManyToMany` fields are shown as a grid.




***

Continue with the manual at [supported properties list](Supported-properties-list).
In JPA you have many types of relationships: one-to-one, one-to-many, many-to-one, many-to-many. 
Here we will have a look at what Mateu infers from those fields.

## X-to-one

The fields annotated with `@ManyToOne` or `@OneToOne` are by default displayed as a combobox. 

In case we know that there are only a few options available we can also annotate the field with `@UseRadioButtons` so a radio button group is displayed instead.

## X-to-many

The fields annotated with `@ManyToMany` or `@OneToMany` are by default displayed as a multi select combobox. 

In case we know that there are only a few options available we can also annotate the field with `@UseCheckboxes` so a check box group is displayed instead.

In case the cascade type stated in the annotation is `ALL` or `PERSIST` an embedded crud is displayed instead, as far as the target class is not abstract.

If the target class is abstract or if the `mappedBy` attribute in the annotation is present then the view becomes read only and a crud is displayed. That means that we would modify the other fields by clicking on "Edit" while the x-to-many entities will be managed using the crud.

Please notice that when the `mappedBy` attribute is present then both sides of the relationship are updated. Please also notice that that means that the field can be left as null for old values.

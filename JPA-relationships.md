In JPA you have many types of relationships: one-to-one, one-to-many, many-to-one, many-to-many. 
Here we will have a look at what Mateu infers from those fields.

## Many-to-one

The fields annotated with `@ManyToOne` are by default displayed as a combobox. In case we know that there are only a few options available then we can also annotate the field with `@UseRadioButtons` so a radio button group is displayed instead.
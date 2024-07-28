Mateu infers the UI element from the java fields inside a class.

So far, a `String` fields maps to an input element in the UI, an `int` field maps to an input element which only allows integers,
a `boolean` field maps to a checkbox, and enum field maps to a radio button and so on.

The field label is inferred from the field name, and Mateu looks for JSR-380 javax standard validation annotations to set client side validations.
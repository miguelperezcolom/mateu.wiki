Some times the UI content must change according to user actions, or depending on field values. For example, we can show or hide fields depending on one field value. Or the options of a dropbox or radio buttons could change accordingly to other field value. We could also need to change the color of some content, or enable or disable buttons when a field value changes.

There are several ways to dinamically change the UI:

- using a stylist class
- from within the POJO / entity class
- subclassing referenced objects


### Stylist

You can show or hide fields, and add css classes to fields from a stylist class.

Your stylist class must extend the `AbstractStylist` class, and you must point to it by using the `@Stylist` annotation on your POJO / entity class.

Inside your stylist class you can create methods like `List<String> get<field name>Styles(M model)` to return the list of css classes which apply to `field`, and create methods like `boolean is<field name>Visible(M model)` to say if a field or action is visible or not. 

You can also enable or disable action buttons by creating methods like `boolean isMyActionEnabled(M model)` in your stylist.

### From your POJO / entity class

The same methods that you create at the stylist can be created in your POJO / entity class.

The resultant class can quickly become quite dirty, but for simple cases it can do the work.

### Subclasses

If a referenced field is subclassed then a combobox is shown to select the subclass.

The UI changes accordingly to show the subclass fields. 




***

Continue with the manual at [styling](Styling).
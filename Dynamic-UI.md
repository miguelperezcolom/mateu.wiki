Some times the UI content must change according to user actions, or depending on field values.

For example, we can show or hide fields depending on one field value.

Or the options of a dropbox or radio buttons could change accordingly to other field value.  

We could also need to change the color of some content, or enable or disable buttons when a field value changes.

There are several ways to do this:

- using the stylist
- subclassing referenced objects
- updating other values from with setters


### Stylist

You can show or hide fields, and add css classes to fields from a stylist class.

Your stylist class must extend the `AbstractStylist` class, and you must point to it by using the `@Stylist` annotation on your POJO / entity class.

In your stylist class you can create methods like `List<String> get<field name>Styles(M model)` to return the list of css classes which apply to `field`, and create method like `boolean is<field name>Visible(M model)` to say if a field is visible or not. 

You can also enable or disable action buttons by creating methods like `boolean isMyActionEnabled(M model)` in your stylist.

### Subclasses



### Code inside setters


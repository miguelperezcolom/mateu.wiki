To create a mateu-mdd application you basically have 2 tasks:

- create a model
- define your app structure and menus

Remember you can create the model using JPA, a relational database, a nosql database or POJOS.

This chapter focus on the second point.

## App structure

An application can be quite huge, with lots of menus and submenus.

To deal with little and big applications we have created a clear application structure.

- Application
  - Areas
    - Modules
      - Menus

So, your application will extend BaseMDDApplication.

By extending BaseMDDApplication you will have to implement the buildAreas() method.

Here you will return a list of the Areas of your application.

An area is a big piece of your application (e.g. admin, financial, operations, booking, ...).

You users will always be in 1 only area while working with your app, and will only see the options available in their current area.

If they want to do something which is in another area of your application, they will have to switch to that area to see the menus ad choose the option.

In fact, there is a search in menus option so he can directly call that menu option, but the idea is that the user will only see at each moment the options for the area he is working at.

If your app has only 1 area, all this behaviour is hidden.


 

 
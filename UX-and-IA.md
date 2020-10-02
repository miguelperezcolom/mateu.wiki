I have done my best with Mateu UIs to provide the best user experience (UX) possible. Along this chapter we will review the information architecture (IA) and user experience (UX) considerations that have been used to build the Mateu user interface.

## Navigation tree 

In order to explain the information architecture (IA) for Mateu UIs I will start by providing a navigation map of the resulting site:

- public home
  - menu options
- login
  - register
  - lost password
  - private home
    - menu options

where "menu options" stands for any of:

- listings
  - record editors
    - field editors
- custom components
- parameters forms for method calls

As you can see, the first level is about authentication. This level is **optional** and is only visible if you have marked parts of your UI as private. If there is nothing marked as private, then there is no private part of the site. If everything is private, then there is no public home and the first thing the user sees is the login form.

Both the public and the private zones are structured in areas, though this complexity is hidden and transparent for the user. If you have created areas they will appear as the main menu options, and all of the menus and submenus will be options of each area menu. If you have not declared areas the basic menu options will appear directly in the main application menu.
 
Depending on the field complexity specific field editors will be opened for such complex fields (e.g. for embeded objects or collections). Reference fields (e.g. @ManyToOne or @OneToOne annotated fields) will allow to open an editor for that field value if the user is auhorized.

## Wireframes



## User experience 


## Conclusion

todo: terminar...



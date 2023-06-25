I have done my best with Mateu UIs to provide the best user experience (UX) possible. Along this chapter we will review the information architecture and UX considerations that have been used to build the Mateu user interface.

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

Also, inside each listing we will find:

- header
- sums
- main filters
  - all filters
- actions
- list of found items

And inside each editor we will find:

- header
- kpis
- actions
- sections (only one sections visible at a time)
  - field groups
    - fields
      - field related actions

As you can see, the first level is about authentication. This level is **optional** and is only visible if you have marked parts of your UI as private. If there is nothing marked as private, then there is no private part of the site. If everything is private, then there is no public home and the first thing the user sees is the login form.

Both the public and the private zones are structured in areas, though this complexity is hidden and transparent for the user. If you have created areas they will appear as the main menu options, and all of the menus and submenus will be options of each area menu. If you have not declared areas the basic menu options will appear directly in the main application menu.
 
Depending on the field complexity specific field editors will be opened for such complex fields (e.g. for embeded objects or collections). Reference fields (e.g. @ManyToOne or @OneToOne annotated fields) will allow to open an editor for that field value if the user is authorized.

## Wireframes

A UI is composed of a header and a slot for the step:

<p align="center"><img src="https://github.com/miguelperezcolom/mateu-mdd/blob/master/doc/images/ia_ui.png?raw=true" width="400"/></p>

The header is optional, and is only visible it there is a menu to be shown.

The View is the top level structure for an step which is, basically, a set of slots which matches the typical html5 page structure:

<p align="center"><img src="https://github.com/miguelperezcolom/mateu-mdd/blob/master/doc/images/ia_view.png?raw=true" width="400"/></p>

Any of the slots is optional, and will only be visible if it has some content. The slot itself is just a container of components which are layered one below the other:

<p align="center"><img src="https://github.com/miguelperezcolom/mateu-mdd/blob/master/doc/images/ia_slot.png?raw=true" width="200"/></p>


## User experience 

User experience (UX) is embraced as much as possible by taking advantage of everything I know:

- clean user interface
- font sizes and styles are used for semantics
- mouseover effects for identifying clickable areas
- information is positioned according to relevance
- all browser facilities work as expected:
  - significant page titles
  - history
  - back and forward navigation
  - bookmarks
  - multiple tabs opened at the same time
- minimum steps for every task
- social login
- menu search
- keyboard shortcuts for common tasks (`Ctrl+S` for save, `Enter` for search, ...) 
- responsive website  


## Conclusion

I think the final user experience is quite good and smooth. The user finds a user interface which works as he expects, which is clean and where information is well hierarchized and where important things are calling your attention. Also, it is a responsive web application and it is made evident: it feels like a web application and all of the browser facilities (history, significant urls, ...) work as expected.




> aquí explicamos la estructura de la metadata que describe un mantenimiento

# CRUD metadata

- _entityclassname
- _rawtitle (the class name, in plural)
- _subclasses ()
  - _name
  - _type
  - _editorform getEditorForm(s)
- _searchform (deprecated?)
- _fields
- _columns
- _actions
  - _entityClassName
  - _name from @Action
  - _callonenterkeypressed if @A.callOnEnterKeyPressed
  - _addasbutton if @A.addAsButton
  - _methodname
  - _parameters list of fields
  - _form same as parameters (redundant?)
  - _returntype
- _editorform
- _indelibe if class is @Indelible



# MDDLink

- caption
- entityclassname
- metadata
- actiontype (openeditor | openlist)
- data
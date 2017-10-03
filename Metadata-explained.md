> aquí explicamos la estructura de la metadata que describe un mantenimiento

# CRUD metadata

- _entityClassName
- _rawtitle (the class name, in plural)
- _subclasses ()
  - _name
  - _type
  - _editorform getEditorForm(s)
- _searchform (deprecated?)
- _fields
  - if @SearchFilter or @SearchFilters
    - if not present @Ignored
      - _leftjoin = f.getName() if is an Entity and not @Required
    - _cellstylegenerator = @CellStyleGenerator.value if @CSG is present
    - _label = @SF.value
    - _exactmatch if @SF.exactMatch
    - if @SF.field
      - _qlname = xxxxxxxxx
  - else if @ListColumn
  - else if @SearchFilterIsNull
  - else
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


# get(serevrSideControllerKey, entityClassName, id)

 Returns object fields/values plus:

- _tostring toString()
- _subtitle @Subtitle
- _badges @Badges on method returning `List<Data>`
- _links @Links on method  returning `List<MDDLink>`
- _title from class name




# MDDLink

- _caption
- _entityclassname
- _metadata
- _actiontype (openeditor | openlist)
- _data
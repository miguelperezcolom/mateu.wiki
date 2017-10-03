> aquí explicamos la estructura de la metadata que describe un mantenimiento

# CRUD metadata

- _entityClassName
- _rawtitle (the class name, in plural)
- _subclasses ()
  - _name
  - _type
  - _editorform getEditorForm(s)
- _searchform (deprecated?)
- _fields (if not present @Ignored)
  - _leftjoin = f.getName() if is an Entity and not @Required
  - _cellstylegenerator = @CellStyleGenerator.value if @CSG is present
  - if @SearchFilter or @SearchFilters
    - _label = @SF.value if present
    - _exactmatch if @SF.exactMatch
    - if @SF.field
      - _qlname = f.getName() + "." + @SF.field
      - aux = f.getGenericClass()
      - if aux
        - _innerjoin = f.getName()
        - _qlname = @SF.field
      - else
        - aux = f.getType()
      - fi
      - search on the destination class for the field named @SF.field
        - f = @SF.field
    - else if @SF.ql
       - _qlname = @SF.ql
    - else
       - _qlname = f.getName()
  - else if @ListColumn
    - _label = @LC.value if present
    - if @LC.field
      - _qlname = f.getName() + "." + @LC.field
      - search @LC.field inside the destination type and use it (f = x)
    - else if @LC.ql is present
      - _colql = @LC.ql
    - else 
      - _qlname = f.getName()
    - fi
    - if @LC.order
      - _order = 0
      - _ordercol = f.getName()
    - _colwidth = @LC.width if present
  - else if @SearchFilterIsNull
    - _isnull = true
    - _label = @SFIN.value
    - if @SFN.field
      - _qlname = f.getName() + "." + @SFIN.field
      - search @SFIN.field inside the destination type and use it (f = x)
    - else if @SFN.ql
      - _qlname = @SFIN.ql
    - else 
      - _qlname = f.getName()
  - else
    - _qlname = f.getName()
  - fi
  - _required if @Required
  - if @Order
    - _order = @O.priority
    - _orderdesc = @O.desc
    - _ordercol = f.getName()
  - _starttab = @Tab.value if @Tab
  - _endtabs if @EndTabs
  - _unmodifiable if @Unmodifiable
  - _type
   > completar...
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
> aquí explicamos la estructura de la metadata que describe un mantenimiento

# CRUD metadata

- _entityClassName
- _rawtitle (the class name, in plural)
- _subclasses ()
  - _name
  - _type
  - _editorform getEditorForm(s)
- _searchform
  - _columns
  - _fields
- _fields
  - see (i)
- _columns 
  - see (i)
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
- _newnotallowed if class is @NewNotAllowed



# Field (i)

(if not present @Ignored)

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
    - boolean if @SearchFieldIsNull
    - output if @Output or @SearchFieldAnnotation and not building columns
    - textarea if @TextArea
    - id if @Id and not building form and @GeneratedValue
    - pk if @Id and not building form and NOT @GeneratedValue
    - int if int
    - long if long
    - string if string
    - double if double
    - boolean if boolean
    - string if f.getType() implements Translated
    - date if LocalDate
    - datetime if LocalDateTime
    - textarea if @ElementCollection
    - data if Data
    - userdata if UserData
    - else
      - if is an Entity
        - if implements File
          - _type = file
        - else
          - _type = entity
          - _translation = true if type implements Translated
          - if not building form then _qlname = _qlname + "." + <field named "name" or "title">
          - in default ql replace .name for .<field named "name" or "title">
          - if building form then _qlname = _qlname + "." + <field annotated with @Id>
          - if _leftjoin not empty then _leftjoinql = <field annotated with @Id> 
          - if entity is annotated with @UseIdToSelect
            - _useidtoselect = true
            - _idtype = <field annotated with @Id>
            - defaultql = select x.id, x.name from <entity> x where x.id = xxxx
            - _ql = @UITS.ql if present
            - _ql = default ql if @UITS.ql is not present
          - else if entity is annotated with @UseAutoCompleteToSelect
            - _useautocompletetoselect = true
            - _ql = @UATS.ql if present
            - _ql = default ql if @UATS.ql is not present
          - else if entity is annotated with @QLForCombo
            - _ql = @QLFC.ql if present
            - _ql = default ql if @QLFC.ql is not present
          fi
        - fi
      - else if it is an enum
        - _type = enum
        - _values = list of Pair x,x for each enum constant
        - _enumtype = canonical name of enum type
        - _leftjoinql = f.getName()      
      - else if it is a List
        - if field is annotated with @OwnedList
          - _type = grid
          - _cols = list of columns
            - field inserted as a column. See (i)
        - else
          - _type = list
          - _entityClassName = generic class name
          - if generic type is annotated with @QLForCombo
            - _ql = @QLFC.ql if @QLFC.ql is present
        - fi
      - fi
   - _id = f.getId()
   - if @Selection
     - _id = "selection"
     - _type = listdata
   - _width depends on the type (int, double, boolean string)
   - _align depends on the type (int, double, boolean string)
   - _startsline if @StartsLine
   - if _label is empty
     - _label = @Caption.value if present
     - _label = f.getName() capitalized


# MDDLink

- _caption
- _entityclassname
- _metadata
- _actiontype (openeditor | openlist)
- _data



# In every DataStore

- __id = UUID
- _selected true or false


# get(serverSideControllerKey, entityClassName, id)

 Returns object fields/values plus:

- _tostring toString()
- _subtitle @Subtitle
- _badges @Badges on method returning `List<Data>`
- _links @Links on method  returning `List<MDDLink>`
- _title from class name



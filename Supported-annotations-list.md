# Propietary annotations list (Under review)


## @Action
### Description
Use this annotation to publish a method. 
### Scope
METHOD
### Parameters
|Name|Description|
|---|---|
|value|Label for the button|
|icon|Icon for the button. Use VaadinIcons to choose one icon|
|callOnEnterKeyPressed|If true then it is called when the user presses the enter key while the form is focused|
|addAsAButton|If true it will be added as a button inside the form instead of being added at the form's toolbar|
|confirmationMessage|If not empty then a confirm dialog with this message will be shown to the user before performing the action|
|keepOpened|When set to true and shown in an editor, the editor will not be closed after action execution. By default we go back to the CRUD list|
|order|Order for showing in the action bar. Java reflection does not guarantee the order of methods when we ask for them|
|style|Set an style for this button. Use ValoTheme.BUTTON_xx values|
|saveBefore|when shown in an editor, save will be performed before action execution|
|saveAfter|when shown in an editor, save will be performed after action execution|

### Example

```java
    @Action(name = "test 2")
    public void test2() {
        System.out.println("test 2!!!");
    }
```




## @Caption

### Description

Use it to state a label for the field / parameter

### Scope

FIELD, PARAMETER

### Parameters

|Name|Description|
|---|---|
|value|text to be shown|

### Example

```java
    @Action(name = "Test 1")
    public static void test1(@NotNull @Caption("First name") String a, 
                                           @Caption("Last name")String b) {
        System.out.println("test1(" + a + ", " + b + ")");
    }
```




## @CellStyleGenerator

### Description

Use it to state a CellStyleGenerator for a field column.

### Scope

FIELD

### Parameters

|Name|Type|Description|
|---|---|---|
|value|Class|Class implementing the CellStyleGenerator interface|

### Example

```java
    @ListColumn
    @CellStyleGenerator(IconCellStyleGenerator.class)
    private String icon;
```





## @Code

### Description

Use it to tell Mateu MDD that it must use the AceEditor to edit this field

### Scope

FIELD

### Parameters

|Name|Type|Description|
|---|---|---|
|mode|String|The language. E.g. javascript, java, scala, ...|
|theme|String|The editor style. E.g. eclipse, github, terminal, textmate, ...|

### Example

```java
    @Code
    private String myCode;
```






## @ColumnWidth

### Description

Use it for setting a column width

### Scope

FIELD

### Parameters

|Name|Type|Description|
|---|---|---|
|value|double|The desired column with|

### Example

```java
    @ColumnWidth(150)
    @NotEmpty
    private String invoiceNumber;
```







## @DataProvider

### Description

Use it to set the possible values for a field. Tipically used for nested comboboxes, or fields visible or not depending on other fields values

### Scope

FIELD, PARAMETER

### Parameters

|Name|Type|Description|
|---|---|---|
|dataProvider|Class<? extends AbstractDataProvider>|The DataProvider class|
|itemCaptionGenerator|Class<? extends ItemCaptionGenerator>|The ItemCaptionGenerator class|

### Example

```java
    @DataProvider(dataProvider = MyDataProvider.class)
    private String stringField;
```








## @DependsOn

### Description

Use it to tell Mateu MDD to call this method each time one of the listed fields change

### Scope

METHOD

### Parameters

|Name|Type|Description|
|---|---|---|
|value|String|Comma separated list of fields to watch at|

### Example

```java
    @DependsOn("state")
    public DataProvider getCityDataProvider() throws Throwable {
        return new JPQLListDataProvider("select x from " + City.class.getName() + " x " 
                 + ((getState() != null)?" where x.state.id = " + getState().getId():""));
    }
```







## @EndTabs

### Description

Use it when you want to close a tabs element. By default it would be closed with te las field of the class.

### Scope

FIELD

### Parameters

None

### Example

```java

    @EndTabs
    private String address;

```









## @FieldsFilter

### Description

Use it when you want to show only some fields on a child (Collection field) entity.

### Scope

FIELD

### Parameters

|Name|Type|Description|
|---|---|---|
|value|String|Comma separated list of fields to show|

### Example

```java

    @OneToMany(cascade = CascadeType.ALL, mappedBy = "hotelContract")
    @FieldsFilter("date,amount,paid")
    private List<HotelContractDueDate> dueDates = new ArrayList<>();


```








## @FullWidth

### Description

Use it when you want to state that the annotated field must be full width (as wide as the screen).

### Scope

FIELD, PARAMETER, METHOD

### Parameters
None
### Example

```java

    @FullWidth
    @ElementCollection
    private List<String> akas = new ArrayList<>();

```




## @Help

### Description

Use it to state a help message for the annotated field.

### Scope

FIELD, PARAMETER

### Parameters

|Name|Type|Description|
|---|---|---|
|value|String|Help message|


### Example

```java

    @SearchFilter
    @Help("Full name of the user")
    private String name;

```






## @Html

### Description

Use it to tell Mateu MDD that it must use a RichTextArea to edit this field

### Scope

FIELD

### Parameters

None

### Example

```java
    @Html
    private String someHtmlValue;
```






## @HtmlCol

### Description

Use it to tell Mateu MDD that this field must be read as Html when shown in a grid

### Scope

FIELD

### Parameters

None

### Example

```java
    @HtmlCol
    @ColumnWidth(100)
    private String icons;
```










## @IFrame

### Description

Use it to tell Mateu MDD that this field holds an URL and must be shown as an Iframe inside the app

### Scope

FIELD, METHOD

### Parameters

None

### Example

```java
    @IFrame
    public static URL returnURLInIframe() throws MalformedURLException {
        return new URL("http://elpais.es");
    }
```





## @Ignored
### Description

Use it to state that a field should not be shown neither at the search list nor at the edition form.

### Scope

FIELD

### Parameters

None

### Example

```java

    @Ignored
    private String password;

```








## @Indelible

### Description

Use it to state that no "Delete" button should be shown.

### Scope

TYPE

### Parameters

None
### Example

```java

/**
 * Created by miguel on 28/4/17.
 */
@Entity(name = "Task")
@Getter
@Setter
@NewNotAllowed
@Indelible
public abstract class AbstractTask {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private long id;

```





## @Keep
### Description

Use it to state that a field value should remain when you choose to "save and create" a new object by using the Ctrl + Alt + S shortcut in an editor.

### Scope

FIELD

### Parameters

None

### Example

```java
    @ManyToOne
    @NotNull
    @Keep
    private User owner;

```





## @KPI
### Description

Use it to state that a field should be shown as a KPI in the list view or in the editor view

### Scope

FIELD

### Parameters

|Name|Type|Description|
|---|---|---|
|reversed|boolean|Set it when it is a boolean value and false means positive and true means negative|

### Example

```java
    @KPI
    private LocalDateTime lastLogin;

    @KPI
    private int failedLogins;
```






## @KPIInline
### Description

Use it to state that a field should be shown as a big KPI, typically inside a dashboard

### Scope

FIELD

### Parameters

|Name|Type|Description|
|---|---|---|
|reversed|boolean|Set it when it is a boolean value and false means positive and true means negative|
|style|String|For changing the style of this KPI|

### Example

```java
    @KPIInline(style = CSS.SUPERKPI)
    private int bookingsToday = 53;
```



### Updated till here!!!



## @ListColumn

### Description

Use it when you want to state that the annotated field should be used to create a column at the list view.

### Scope

FIELD

### Parameters

|Name|Type|Description|
|---|---|---|
|value|String|The column caption|
|ql|String|Use it to override the default generated jpql for this column|
|field|String|Use it when you want to show a nested field|
|order|boolean|Use it if you want this field to be included in the order part of the JPQL statement|
|width|int|With of the column, in pixels|


### Example

```java

    @ListColumn("Name")
    private String name;

```

## @ListColumns

### Description

Holder for a list of @ListColumn, as @ListColumn can happen several times for the same field.

### Scope

FIELD

### Parameters

|Name|Type|Description|
|---|---|---|
|value|ListColumn[]|The list of @ListColumn annotations|


### Example

```java

    @Tab("General")
    @FullWidth
    @ManyToOne
    @NotNull
    @SearchFilter(value="Booking Id", field = "id")
    @SearchFilter(field = "agencyReference")
    @SearchFilter(field = "agency")
    @ListColumn(value="Boking", field = "id")
    @ListColumn(field = "agencyReference", width = 150)
    @ListColumn(field = "agency", width = 150)
    @SearchFilter(field = "leadName")
    @ListColumn(field = "leadName")
    private Booking booking;

```

## @MapLabels

### Description

Captions (or labels) for a map field.

### Scope

FIELD

### Parameters

|Name|Type|Description|
|---|---|---|
|labelForKey|String|Label for the key|
|labelForValue|String|Label for the value|


### Example

```java

    @ElementCollection
    @MapLabels(labelForKey = "Moneda", labelForValue = "Usuario")
    @KeyClass(Currency.class)
    @ValueClass(User.class)
    private Map<String, String> currencyUser = new HashMap<>();

```

## @NewNotAllowed

### Description

Use it to avoid showing the "New" button in the list view.

### Scope

TYPE

### Parameters

None

### Example

```java

@Entity
@Getter@Setter
@NewNotAllowed
public class AuthToken {

    @Id
    private String id;

```

## @NotInEditor

### Description

Use it when you want a field not to be shown in the editor view.

### Scope

FIELD

### Parameters

None

### Example

```java

    @NotInEditor
    @ListColumn
    @CellStyleGenerator(IconCellStyleGenerator.class)
    private String icon;

```

## @NotInList

### Description

Use it when you a want a field not to be shown in a lit view columns. 

### Scope

FIELD

### Parameters

None

### Example

```java

    @ManyToOne
    @NotInList
    private TransferPoint alternatePointForShuttle;

```

## @OptionsClass

### Description

Use this annotation when you want the user to choose from a list of entities. The field annotated with @Id will be used.

### Scope

FIELD

### Parameters

|Name|Type|Description|
|---|---|---|
|value|Class|Entity class to fill the combo|


### Example

```java

    @OptionsClass(RoomType.class)
    private String room;

```


## @OptionsQL

### Description

Use this annotation when you want the user to choose from the result of JPQL query. The first column will be used.

### Scope

FIELD

### Parameters

|Name|Type|Description|
|---|---|---|
|value|String|The JPQL sentence used to fill the combo|


### Example

```java

    @OptionsQL("select x.code, x.name from RoomType x order by x.name")
    private String room;

```

## @Order

### Description

Use it to state the appearance of a field inside the order part of the JPQL query used in the list view.

### Scope

FIELD

### Parameters

|Name|Type|Description|
|---|---|---|
|desc|boolean|If true the order will be descendant, otherwise ascendant|
|priority|int|In which part of the ordering clause it must appear|

### Example

```java

    @Order(desc = true, priority = 10)
    private long id;

```


## @Output

### Description

Use it to state that this field must appear as a read only value in the editor form.

### Scope

FIELD

### Parameters

None

### Example

```java

    @Embedded
    @Output
    private Audit audit = new Audit();

```

## @Owned

### Description

Use it to state that the referenced object is edited inside this editor form.

### Scope

FIELD

### Parameters

|Name|Type|Description|
|---|---|---|
|fields|String|Comma separated list of fields|
|label|String|Comma separated list of labels for fields|

### Example

```java

    @ManyToOne(cascade = CascadeType.ALL)
    @Owned
    private Propiedad hijo;

```

## @OwnedList

### Description

Use it to state that the referenced objects are edited inside this editor form, as a table.

### Scope

FIELD

### Parameters

|Name|Type|Description|
|---|---|---|
|fields|String|Comma separated list of columns|
|label|String|Comma separated list of labels for columns|
|totalize|String|Comma separated list of columns which must be totalized|

### Example

```java

    @OneToMany
    @OwnedList
    private List<InvoiceLine> lines = new ArrayList<>();

```

## @Parameter

### Description

Use it to state a parameter's caption

### Scope

PARAMETER

### Parameters

|Name|Type|Description|
|---|---|---|
|name|String|The parameter caption/label|

### Example


```java

    @Action(name = "Create token")
    public void createToken(EntityManager em, @NotNull @Parameter(name = "Agency") Actor a
            , @Parameter(name = "Hotel") Hotel h) throws IOException {
        AuthToken t = new AuthToken();
        em.persist(t);
        t.setActor(a);
        t.setHotel(h);
        t.setUser(this);
        t.setMaturity(null);
        t.setActive(true);

        t.setId(t.createId(this));
    }

```

## @Private
### Description
Use it when you want a view to be private 
### Scope
TYPE
### Parameters
None
### Example

```java

@Entity
@Private
@Table(name = "_USER")
@Getter@Setter
public class User {


```


## @QLForCombo
### Description
By default a combo is used to view ManyToOne references. Use this annotation when you want to override the default JPQL sentence used to fill the combo. 
### Scope
TYPE
### Parameters
|Name|Type|Description|
|---|---|---|
|ql|String|The JPQL sentence|
### Example
```java

@Entity
@Getter
@Setter
@QLForCombo(ql = "select x.code, x.name.es from HotelCategory x order by x.name.es")
public class HotelCategory {

    @Id
    private String code;

```

## @SameLine
### Description
By default fields are shown in a new line. Use it to override the default behaviour and sow this filed in the same line as the previous field.
### Scope
FIELD, PARAMETER
### Parameters
None
### Example

```java
    
    private String pop3Host;

    @SameLine
    private String pop3User;

    @SameLine
    private String pop3Password;

    @SameLine
    private String pop3ReboundToEmail;

```

## @SearchFilter
### Description
Use it to state that a field should be used as a search filter at the list view.
### Scope
FIELD
### Parameters
|Name|Type|Description|
|---|---|---|
|value|String|Caption/label|
|ql|String|The JPQL sentence|
|field|String|Used to state a nested field when it is an entity reference|
|exactMatch|String|By default all string matches are ilike '%xxx%' (contains and case insensitive). If true then the match must be exact|
### Example

```java

    @ListColumn("Name")
    @NotNull
    @SearchFilter
    private String name;

```
## @SearchFilterIsNull
### Description
Same as @SearchFilter, but it shows a checkbox and, when marked, a "is null" filter is added to the JPQL sentence.
### Scope
FIELD
### Parameters
|Name|Type|Description|
|---|---|---|
|value|String|Caption/label|
|ql|String|The JPQL sentence|
|field|String|Used to state a nested field when it is an entity reference|

### Example

```java

    @ManyToOne
    @SearchFilter
    @SearchFilterIsNull(value = "Unmapped")
    private TransferPoint point;

```


## @SearchFilters
### Description
Used to contain several @SearchFilter annotations.
### Scope
FIELD
### Parameters
|Name|Type|Description|
|---|---|---|
|value|SearchFilter[]|A list of @SearchFilter annotations|

### Example

```java

    @Tab("General")
    @FullWidth
    @ManyToOne
    @NotNull
    @SearchFilter(value="Booking Id", field = "id")
    @SearchFilter(field = "agencyReference")
    @SearchFilter(field = "agency")
    @ListColumn(value="Boking", field = "id")
    @ListColumn(field = "agencyReference", width = 150)
    @ListColumn(field = "agency", width = 150)
    @SearchFilter(field = "leadName")
    @ListColumn(field = "leadName")
    private Booking booking;

```

## @Selection
### Description
Used to state that a List<Data> with the selected items at the list view must be injected at the annotated parameter.
### Scope
PARAMETER
### Parameters
None
### Example
```java

    @Action(name = "Price")
    public static void price(EntityManager em, @Selection List<Data> selection) {
        for (Data d : selection) {
            PurchaseOrder po = em.find(PurchaseOrder.class, d.get("_id"));
            try {
                po.price(em);
            } catch (Throwable e) {
                e.printStackTrace();
            }
        }
    }

```

## Separator
### Description
Used to add a separator before this field.
### Scope
FIELD, PARAMETER
### Parameters
|Name|Type|Description|
|---|---|---|
|value|String|Caption/label|

### Example

```java

    @Separator("More data")
    private String email;

```


## @Show
### Description
Used to include the result of calling a method as an output field.
### Scope
METHOD
### Parameters
|Name|Type|Description|
|---|---|---|
|value|String|Caption/label for this pseudo field|

### Example

```java

    @Show("Texto")
    public String test2() {
        return "Hola!!!";
    }


```


## @ShowAsHtml
### Description
Same as @Show, but the resulting text is parsed as html.
### Scope
METHOD
### Parameters
|Name|Type|Description|
|---|---|---|
|value|String|Caption/label for this pseudo field|

### Example

```java

    @ShowAsHtml("Método")
    public String metodo() {
        return "<h1>Hola!!!</h1>";
    }

```


## @StartTabs
### Description
Use it to start a new tabs container inside a parent tab.
### Scope
FIELD
### Parameters
None
### Example

```java

    @StartTabs
    @FullWidth
    @Tab("General")
    private String currencyIsoCode;

```

## @Stereotype
### Description
Use it to show this field wtih a different behaviour
### Scope
FIELD
### Parameters
|Name|Type|Description|
|---|---|---|
|value|Class|A converter class|

### Example

```java

    @Stereotype(Converter1.class)
    private String a;

```

```java

public class Converter1 implements Converter<String, Integer> {


    @Override
    public Integer load(String from) {
        return (from != null)?Integer.parseInt(from):null;
    }

    @Override
    public String save(Integer from) {
        return (from != null)?"" + from:null;
    }
}

```

## @Subtitle
### Description
The annotated method will be called to guess the editor view subtitle.
### Scope
METHOD
### Parameters
None
### Example

```java

    @Subtitle
    public String getSubitle() {
        String s = super.toString();
        TransferService r = null;
        for (Service sv : getBooking().getServices()) {
            if (sv.getId() != getId() && sv instanceof TransferService) {
                r = (TransferService) sv;
                break;
            }
        }
        s += ". ";
        if (r != null) {
            if (TransferDirection.OUTBOUND.equals(r.getDirection())) s += "Returns " 
              + r.getFlightTime().format(
                     DateTimeFormatter.ofPattern("yyyy-MM-dd hh:mm")) 
              + ". ";
            else  s += "Arrives " + 
              r.getFlightTime().format(
                     DateTimeFormatter.ofPattern("yyyy-MM-dd hh:mm")) 
              + ". ";
        } else s += "This is the only service in this booking. ";
        if (isArrivalNoShow()) {
            s += "Arrival was no show. ";
        }
        return s;
    }

```

## @Tab
### Description
Use it to start a tab containing the following fields.
### Scope
FIELD
### Parameters
|Name|Type|Description|
|---|---|---|
|value|String|The tab caption/label|

### Example

```java

    @Tab("Listas")
    @FullWidth
    @ElementCollection
    private List<String> akas = new ArrayList<>();

```

## @Table
### Description
Use it to show a table containing the list elements instead of showing a grid (with a scrollbar).
### Scope
FIELD
### Parameters
|Name|Type|Description|
|---|---|---|
|fields|String|Comma separated list of columns|
|label|String|Comma separated list of labels for columns|
|totalize|String|Comma separated list of columns which must be totalized|

### Example

NO IMPLEMENTADO TODAVÍA

## @TextArea
### Description
Use it on String fields when you want a textarea to be used instead of a simple text field.
### Scope
FIELD, PARAMETER
### Parameters
None
### Example

```java

    @TextArea
    private String xslfoForContract;

```

## @Unmodifiable
### Description
Use it on fields which can only be edited for new records, not when modifying an existing entity.
### Scope
FIELD
### Parameters
None
### Example

```java

    @Unmodifiable
    private String xxx;

```


## @UseAutocompleteToSelect (COMPROBAR QUE FUNCIONA)
### Description
For a ManyToOne relation, use autocomplete instead of a combo to select the referenced entity. It will search inside the "name" field, if present.
### Scope
TYPE
### Parameters
|Name|Type|Description|
|---|---|---|
|ql|String|JPQL sentence to use, replacing xxxx by the text field content|

### Example

```java

/**
 * Created by miguel on 25/2/17.
 */
@Entity
@Getter
@Setter
@UseAutocompleteToSelect
public class TransferPoint {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private long id;

```
## @UseGridToSelect
### Description
In a ManyToOne relation field, use a grid to select the referenced entity instead of using a combo.
### Scope
FIELD
### Parameters
|Name|Type|Description|
|---|---|---|
|ql|String|JPQL sentence to use to fill the grid|
|data|String|Model attribute to gather the list from|

### Example

```java

    @UseGridToSelect(data = "opciones")
    @NotNull
    private Option option;

    @Override
    public String getTitle() {
        return "Paso 3";
    }

    @Override
    public Data getData(UserData user, EntityManager em, Data in) throws Throwable {
        Data out = new Data();

        List<Data> l = new ArrayList<>();
        for (Option o : getOptions()) {
            Data d;
            l.add(d = new Data());
            ERPServiceImpl.fillData(user, em, d, o);
        }
        out.set("option_data", l);

        return out;
    }

    private List<Option> getOptions() {
        List<Option> l = new ArrayList<>();
        l.add(new Option("Palma", "Hotel Don Juan", "***", 
              "2 pax in 1 Double room", "Bed & breakfast", 342.10, "EUR", 
              "iwuedw98y23e237e2b3e23e7iy2dg39ew7293e2397et23igd2g3ed2g3et23798eg23=="));
        l.add(new Option("Palma", "Hotel Don Juan", "***", 
              "2 pax in 1 Double room", "Half board", 510, "EUR", 
              "iwuedw98y23e237e2b3e23e7iy2dg39ew7293e2397et23igd2g3ed2g3et23798eg23=="));
        l.add(new Option("Palma", "Hotel Don Juan", "***", 
              "2 pax in 1 Double room", "Full board", 615.30, "EUR", 
              "iwuedw98y23e237e2b3e23e7iy2dg39ew7293e2397et23igd2g3ed2g3et23798eg23=="));
        return l;
    }

```

## @UseIdToSelect
### Description
For a ManyToOne relation, use an id base autocomplete field instead of a combo to select the referenced entity. It will search inside the @Id annotated field, if present.
### Scope
TYPE
### Parameters
|Name|Type|Description|
|---|---|---|
|ql|String|JPQL sentence to use, replacing xxxx by the text field content|

### Example

```java

/**
 * holder for booking. Basically a booking locator associated with a customer, under which we will
 * keep a list of booked services, charges, etc
 *
 * Created by miguel on 13/9/16.
 */
@Entity
@Getter
@Setter
@UseIdToSelect(ql = "select x.id, concat(x.leadName, ' - ', x.agency.name, ' - ', x.id) as text from Booking x where x.id = xxxx")
public class Booking implements WithTriggers {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @SearchFilter
    @Order(desc = true, priority = 10)
    private long id;

    @Embedded
    @Output
    @SearchFilter(field="created")
    @SearchFilter(field="modified")
    private Audit audit;


```


## @ValueClass
### Description
In a Map or a List field, use stated class to present a combo of possible values. Target class @Id annotated field will be used to fill the value part of the map field.
### Scope
FIELD
### Parameters
|Name|Type|Description|
|---|---|---|
|value|Class|The target type|

### Example

```java

    @ElementCollection
    @ValueClass(RoomType.class)
    private List<String> habitaciones = new ArrayList<>();

```

## @ValueQL
### Description
In a Map or a List field, use stated JPQL sentence to present a combo of possible values.
### Scope
FIELD
### Parameters
|Name|Type|Description|
|---|---|---|
|value|String|The JPQL sentence to be used to fill the combo|
### Example

```java

    @ElementCollection
    @ValueQL("select x.id, x.name from RoomType x order by x.name")
    private List<String> habitaciones = new ArrayList<>();

```

## @WeekDays
### Description
Use it on a bool[] field to state that it is a week days flags container.
### Scope
FIELD
### Parameters
None
### Example

```java

    @WeekDays
    private boolean[] weekDays = {false, false, false, false, false, false, false};

```

## @Wizard
### Description
Use it on a parameter to state that a wizard should be used to fill a Data parameter.
### Scope
PARAMETER
### Parameters
|Name|Type|Description|
|---|---|---|
|value|Class|A class extending BaseServerSideWizard|

### Example

```java

    @Action(name = "Test wizard")
    public void testWizard(@Wizard(MiWizard.class) Data parametros) {
        System.out.println("parametros = " + parametros);
    }

```

# JPA and validation supported annotations
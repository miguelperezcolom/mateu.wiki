> lista de las anotaciones, sus parámetros y para que sirven


## @Action
### Description
Use this annotation to publish a method. 
### Scope
METHOD
### Parameters
|Name|Description|
|---|---|
|name|Label for the button|
|callOnEnterKeyPressed|If true then it is called when the user presses the enter key while the form is focused|
|addAsAButton|If true it will be added as a button inside the form instead of being added at the form's toolbar|
|confirmationMessage|If not empty then a confirm dialog with this message will be shown to the user before performing the action|

### Example

```java
    @Action(name = "test 2")
    public void test2() {
        System.out.println("test 2!!!");
    }
```
 


## @Badges
### Description
Use this annotation to state that a method is returning a list of badges to be shown at the top of the page.
### Scope
METHOD
### Parameters
None
### Example
```java
    @Badges
    public List<Data> getBadges() {
        List<Data> l = new ArrayList<>();
        l.add(new Data("_css", "brown", "_value", "" + getTotalNetValue()));
        String s = "";
        ProcessingStatus v = getProcessingStatus();
        if (v != null) switch (v) {
            case INITIAL:
            case DATA_OK: s = "azul"; break;
            case PURCHASEORDERS_SENT:
            case PURCHASEORDERS_READY: s = "naranja"; break;
            case PURCHASEORDERS_CONFIRMED: s = "verde"; break;
            case PURCHASEORDERS_REJECTED: s = "rojo"; break;
        }
        l.add(new Data("_css", s, "_value", "" + getProcessingStatus()));
        return l;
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

## @Badges

### Description

### Scope

### Parameters

### Example


## @Badges

### Description

### Scope

### Parameters

### Example


## @Badges

### Description

### Scope

### Parameters

### Example


## @Badges

### Description

### Scope

### Parameters

### Example


## @Badges

### Description

### Scope

### Parameters

### Example


## @Badges

### Description

### Scope

### Parameters

### Example


## @Badges

### Description

### Scope

### Parameters

### Example


## @Badges

### Description

### Scope

### Parameters

### Example


## @Badges

### Description

### Scope

### Parameters

### Example


## @Badges

### Description

### Scope

### Parameters

### Example


## @Badges

### Description

### Scope

### Parameters

### Example


## @Badges

### Description

### Scope

### Parameters

### Example


## @Badges

### Description

### Scope

### Parameters

### Example


## @Badges

### Description

### Scope

### Parameters

### Example


## @Badges

### Description

### Scope

### Parameters

### Example


## @Badges

### Description

### Scope

### Parameters

### Example


## @Badges

### Description

### Scope

### Parameters

### Example


## @Badges

### Description

### Scope

### Parameters

### Example


## @Badges

### Description

### Scope

### Parameters

### Example


## @Badges

### Description

### Scope

### Parameters

### Example


## @Badges

### Description

### Scope

### Parameters

### Example


## @Badges

### Description

### Scope

### Parameters

### Example


## @Badges

### Description

### Scope

### Parameters

### Example


## @Badges

### Description

### Scope

### Parameters

### Example


## @Badges

### Description

### Scope

### Parameters

### Example


## @Badges

### Description

### Scope

### Parameters

### Example


## @Badges

### Description

### Scope

### Parameters

### Example


## @Badges

### Description

### Scope

### Parameters

### Example

> tanto las anotaciones de mateu mdd como las de jpa
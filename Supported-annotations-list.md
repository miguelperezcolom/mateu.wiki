> lista de las anotaciones, sus parámetros y para que sirven


## @Action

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
 

### Description

Use this annotation to publish a method. 

|Annotation name   |  Scope | Comments |
|---|---|---|
| Action  | METHOD  | Publish a button  |


> tanto las anotaciones de mateu mdd como las de jpa
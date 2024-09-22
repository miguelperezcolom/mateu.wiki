In Mateu for creating a crud you implement the `Crud` interface. The `Crud`interface is defined as follows:

```java
public interface Crud<SearchForm, Row> extends Listing<SearchForm, Row> {
    
}
```

The first parameter in the `Crud` interface is the class defining the filter fields, which will be used when fetching rows.

The first field in that form will always be shown in the crud as the search field while, if there are more field in the form, a button `Filters` will be visible so the user can access and set all the form filters as in the images below:

<p align="center"><img src="images/crud-filters-0.png?raw=true" width="700"/></p>

<p align="center"><img src="images/crud-filters-1.png?raw=true" width="700"/></p>

Please notice that any class can be used for the search form, even the crud itself as here:

```java
public class ProgrammingLanguages
    implements Crud<ProgrammingLanguages, LanguageRow>, HasTitle, HasSubtitle {

  @Placeholder("here the language name")
  String name;

  LanguageRow.LanguageTarget target;

  boolean jvm;

  DatesRange born;

  @Override
  public Flux<LanguageRow> fetchRows(
      ProgrammingLanguages filters, List<SortCriteria> sortOrders, int offset, int limit) {
  }

  @Override
  public Mono<Long> fetchCount(ProgrammingLanguages filters) {
  }

}
```

In the end, the filters object is passed as a parameter to the methods for fetching the rows:

```java
  @Override
  public Flux<LanguageRow> fetchRows(
      ProgrammingLanguages filters, // here the filters 
      List<SortCriteria> sortOrders, 
      int offset, 
      int limit
  ) {
  }
```



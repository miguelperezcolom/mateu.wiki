For deleting records from a crud you must override the method `delete` in the class implementing the `Crud` interface.

E.g.:

```java
  @Override
  public void delete(List<LanguageRow> selection) {
    repo.removeAll(selection);
  }
```

Please note that you receive a list of the selected rows as the parameter.
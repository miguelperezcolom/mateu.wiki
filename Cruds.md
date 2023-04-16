One of the most typical features of any enterprise application is to show crud views to maintain our entities. This means a list view to list our entities, usually applying some filters, and the ability to create new entities, modify and delete them.

Creating a crud in Mateu is so easy as declaring a class which implements the `Crud` interface:

```java
package com.example.demo;

import io.mateu.mdd.core.interfaces.Crud;
import io.mateu.mdd.shared.annotations.MateuUI;
import io.mateu.mdd.shared.interfaces.SortCriteria;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.context.annotation.Scope;
import org.springframework.stereotype.Component;

import java.util.List;

@MateuUI("/crud")
@Component@Scope("prototype")
public class SimpleCrud implements Crud<SearchForm, Row> {

    @Autowired
    SimpleCrudService service;

    @Override
    public List<Row> fetchRows(SearchForm filters, List<SortCriteria> sortOrders,
                               int offset, int limit) throws Throwable {
        return service.fetchRows(filters, sortOrders, offset, limit);
    }

    @Override
    public int fetchCount(SearchForm filters) throws Throwable {
        return service.fetchCount(filters);
    }

}
```

You will also need a class to define the search fields:

```java
package com.example.demoremote.ui.manual;

import lombok.Data;

@Data
public class SearchForm {

    String text;

}
```

And another class to define the columns for the list:

```java
package com.example.demoremote.ui.manual;

import lombok.AllArgsConstructor;
import lombok.Data;
import lombok.NoArgsConstructor;

@Data@AllArgsConstructor@NoArgsConstructor
public class Row {

    String id;

    String name;

    int age;

}
```

Those three classes will result in a list view like this:

<p align="center"><img src="https://github.com/miguelperezcolom/mateu-mdd/blob/master/doc/images/crud.png?raw=true" width="700"/></p>

Obviously the logic for applying the filters, paging and sorting relies on the `SimpleCrudService` service which we injected in our crud and depends on what you have behind (e.g. rest endpoints, JPA entities, an sql database, ...).

If you want to enable the **addition** of new records you just need to overwrite the `Object getNewRecordForm()` method in your crud and return the object which represents that form.

If you want to enable the **edition** of existing records you just need to overwrite the `Object getDetail(Row row)` method in your crud and return the object which holds the form for that row.

Iy you want to enable the **deletion** of existing records you just need to overwrite the `void delete(List<Row> selection)` method in you crud and implement the deletion logic.

By overwriting those methods Mateu will infer that those operations are supported and will paint the corresponding buttons.

Please visit [https://github.com/miguelperezcolom/mateu-mdd/tree/master/demo-remote](https://github.com/miguelperezcolom/mateu-mdd/tree/master/demo-remote) for a complete reference.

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



Please visit [https://github.com/miguelperezcolom/mateu-mdd/tree/master/demo-remote](https://github.com/miguelperezcolom/mateu-mdd/tree/master/demo-remote) for a complete reference.

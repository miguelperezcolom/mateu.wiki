So you want to expose your entity model with GraphQL.

I'm not a big fan of graphql, but I have added it to Mateu MDD.

In order to enable it you just need to add the following property to your appconf.properties file:

```
...
graphql=true
...
```
or add it to your java command like this:

```
java ... -Dgraphql=true ...
```



You will then be able to explore and query your entity model at http://localhost:8080/graphql

You can also play with it at http://localhost:8080/playground

![MDD](https://github.com/miguelperezcolom/mateu-mdd/blob/master/doc/images/playground.png?raw=true)
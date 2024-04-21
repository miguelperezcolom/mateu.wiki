Mateu provides 2 special interfaces: `DynamicUI`, `DynamicStep`, `DynamicForm` and `DynamicCrud`.

```java
public interface DynamicUI {
  Mono<UI> build(ServerHttpRequest serverHttpRequest);
}
```

```java
public interface DynamicUI {
  Mono<UI> build(ServerHttpRequest serverHttpRequest);
}
```

```java
public interface DynamicForm {
    Mono<Form> build(ServerHttpRequest serverHttpRequest);
}
```

```java
public interface DynamicCrud {
    Mono<Crud> build(ServerHttpRequest serverHttpRequest);
}
```

By implementing those interfaces you can directly supply the dtos supplied to the frontend, instead of using annotated classes for defining the UI.


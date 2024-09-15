Mateu provides 4 special interfaces: `DynamicUI`, `DynamicStep`, `DynamicForm` and `DynamicCrud`.

```java
public interface DynamicUI {
    Mono<UI> build(ServerHttpRequest serverHttpRequest);
}
```

```java
public interface DynamicStep {
    Mono<Step> build(ServerHttpRequest serverHttpRequest);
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

By implementing those interfaces you can directly supply the dtos returned to the frontend, instead of using annotated classes for defining the UI. This means you need to understand the api, though.


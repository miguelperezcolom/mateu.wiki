Sometimes you want to add a component which has been defined in another micro service. This meaning you do not have access to the java class which defines that UI fragments.

For those cases you can use the `MicroFrontend` component. E.g.:

```java
  MicroFrontend remote = new MicroFrontend(
          "https://article2.mateu.io/booking/booking_bookings",
          Map.of()
  );
```

You can use that as any other component, so your UI can contain fragments from different micro services.
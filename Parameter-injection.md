When you publish a method from you server side classes there are some parameters whose values will be injected by mateu-mdd.

Those special parameter types are:

- EntityManager: if you want to enclose your method inside a JPA transaction 
- Selected items from the list view

Remember your model object is already binded to the UI.


Some examples:

```java

@Action(name = "Enter inventory")
    public void add(EntityManager em, UserData user,
                    @Parameter(name = "Action") @NotNull InventoryAction action,
                    @Parameter(name = "Start") @NotNull LocalDate start,
                    @Parameter(name = "End") @NotNull LocalDate end,
                    @Parameter(name = "Room") @NotNull RoomType room,
                    @Parameter(name = "Nr of rooms") @NotNull int quantity
                    ) throws Throwable {

```


```java

    @Action(name = "Save and return")
    public Data saveAndReturn(UserData user, Data _data) throws Throwable {
        ERPServiceImpl s = new ERPServiceImpl();
        Data data = (Data) s.set(user, TransferService.class.getName()
                 , TransferService.class.getName(), _data);
        Data aux = _data.get("pickupText");
        _data.set("pickupText", _data.get("dropoffText"));
        _data.set("dropoffText", aux);
        aux = _data.get("pickup");
        _data.set("pickup", _data.get("dropoff"));
        _data.set("dropoff", aux);
        _data.remover("flightNumber");
        _data.remover("flightTime");
        _data.remover("flightOriginOrDestination");
        _data.remover("pickupTime");
        _data.remover("pickupConfirmed");
        _data.remover("pickupConfirmedThrough");
        _data.remover("_id");
        //_data.set("_id", null);
        return _data;
    }


```




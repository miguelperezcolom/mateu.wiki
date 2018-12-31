When you expose a method from you server side classes there are some parameters whose values will be injected by Mateu MDD.

Those special parameter types are:

- `EntityManager`: if you want to enclose your method inside a JPA transaction 
- `PushWriter`: for reporting during long running tasks  
- Selected items from a list view

Remember your model object is already binded to the UI.


Here you have an example of EntityManager injection:

```java

    // here the EntityManager is injected by Mateu MDD
    // and the method is run inside a JPA transtaction

    @Action
    public static Person returnsEntity(EntityManager em) {
        return (Person) em.createQuery("select x from " + 
                          Person.class.getName() + " x").getResultList().get(0);
    }

```


And here you have an example of `PushWriter`injection:


```java

    // Here Mateu MDD injects a PushWriter to push notifications 
    // while the process is running

    @Action
    public static void longRunningTask(PushWriter pw) throws Exception {
        int maxSeconds = 20;
        for (int i = 0; i < maxSeconds; i++) {
            pw.push("Completed " + Math.round(100d * i / maxSeconds) + "%");
            Thread.sleep(1000);
        }
        pw.done("Finished");
    }

```

And here you have an example of CRUD list view selection injection:

```java

    // static method inside the Customer entity
    // the list of Customers contains the items selected by the user
    // in the list view of the CRUD 

    @Action
    public static void sendEmails(UserData user, Set<Customer> selection) 
                                            throws Throwable {
        // iterate the list of customers and send an email to each
    }


```




***

Continue with the manual at [dynamic UI](Dynamic-UI).

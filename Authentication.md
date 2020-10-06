## Basic protection

Mateu UIs are web applications, so all of the authentication mechanisms already available (http basic authentication, JAAS web filters, ...) can be used with Mateu UIs and you can do all of the authentication configuration out of Mateu. 

So, if you want to protect your whole UI, you only need to configure your http server or do it in the application server, whatever you prefer. 

## Public and private parts inside the same UI

If your Mateu UI has both public and private parts, then there are some things you should be aware of. The first thing is that you can use the `@Private` annotation to annotate all of the parts of your UI which are private:

```java

@MateuUI(path = "")
public class SimpleUI {

    @Submenu
    @Private
    ConfigMenu config;

    @PublicHome
    String msg = "Hello world";

    @PrivateHome
    String eyesOnlyMsg = "Hello Mateu";

}

```

Please note that by default all is public. Once that you have annotated some parts of your UI as private, Mateu will use different paths for the public and for the private part of the UI. Please note that Mateu UIs urls have the form `/<public|private>/<area>/<module>/<menu>/.../<option>/...` so you can easily configure any filter at the http server or application server level with any url pattern: **just look at the begining of the url**.


The second thing you should be aware of is that Mateu will add a `Login` button at the public header which, when clicked, will redirect the user to the `/login` url. In the same manner, Mateu will add a `Logout` button at the header when you are inside the private part of the UI, which will redirect the user to `/private/logout` when clicked. You should get rid of those urls and do whatever you have to do (e.g. show a login form, and a bye message).

For a basic UI protection that should be enough. If you only want to separate public from private content you can simply mark whatever part of your UI as `@Private` and resolve the authentication outside of Mateu, by filtering the urls.

## Advanced protection

The third thing you should be aware of is that, if you want to show different menus or change some behaviors depending on the user roles, you should provide an implementation of the `MateuSecurityManager` interface. If you provide an implementaion you can start using the `@Private` annotation attributes for a fine graned access control. For instance:

```java

@MateuUI(path = "")
public class SimpleUI {

    @Submenu
    @Private(roles = "admin,superuser")
    ConfigMenu config;

    @PublicHome
    String msg = "Hello world";

    @PrivateHome
    String eyesOnlyMsg = "Hello Mateu";

}

```

Would make the config menu only visible for users with the `admin` or `superuser` roles.

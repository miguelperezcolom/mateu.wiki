Here we will check how to deal with authentication and authorization for your UI.

# Do it outside of Mateu

Mateu UIs are web applications, so all of the authentication mechanisms already available (http basic authentication, JAAS web filters, ...) can be used with Mateu UIs and you can do all of the authentication configuration out of Mateu. 

So, if you want to protect your UI in an authenticated or not mode (without roles), you only need to configure your http server or do it using Spring Security, whatever you prefer.

# If you are using Keycloak
If you are using keycloak you can just follow these steps...

## Add keycloak to the frontend component

You just need to use the `@KeycloakSecured` annotation to our UI class as follows:

```java

  @MateuUI("")
  @KeycloakSecured(url = "http://keycloak.mateu.io", realm = "prueba", clientId = "cliente")
  public class Home {

  }

```


## Protect your endpoints


# Fine grained UI

If you want a fine grained access controls you can use the `@Private` and `@ReadOnly` annotations in order to hide menu options, actions and fields, or in order to make a field read only according to the user and its roles.

  



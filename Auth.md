Here we will check how to deal with authentication and authorization for your UI.

# Do it outside of Mateu

Mateu UIs are web applications, so all of the authentication mechanisms already available (http basic authentication, JAAS web filters, ...) can be used with Mateu UIs and you can do all of the authentication configuration out of Mateu. 

So, if you want to protect your UI in an authenticated or not mode (without roles), you only need to configure your http server or do it in the application server, whatever you prefer.

# Do it inside Mateu

Please note that a default web filter is created for every Mateu UI. This web filter looks for an implementation of the `MateuSecurityManager` interface and, if found, will use it to validate your users. You can implement this interface by yourself or you can simply add the dependency for one of the provided implementations. More on this [below](#mateusecuritymanager). 

So, if you want to protect your whole UI and you do not want to do it outside Mateu you only need to create a class implementing the  `MateuSecurityManager` interface and annotate your private UI parts withe the `@Private` annotation. 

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

Please note that by default all is public. Once that you have annotated some parts of your UI as private, Mateu will use different paths for the public and for the private part of the UI. So, Mateu will use urls starting with `/public` or urls starting with `/private` depending on the type of content, so you can easily configure any filter at the http server or application server level with any url pattern: **just look at the begining of the url**.


The second thing you should be aware of is that Mateu will add a `Login` button at the public header which, when clicked, will redirect the user to the `/login` url. In the same manner, Mateu will add a `Logout` button at the header when you are inside the private part of the UI, which will redirect the user to `/private/logout` when clicked. You should get rid of those urls and do whatever you have to do (e.g. show a login form, and a bye message).

For a basic UI protection that should be enough. If you only want to separate public from private content you can simply mark whatever part of your UI as `@Private` and resolve the authentication outside of Mateu, by filtering the urls.


## Authorization

The third thing you should be aware of is that, if you want to show different menus or change some behaviors depending on the user roles (authorization), you should provide an implementation of the `MateuSecurityManager` interface. If you provide an implementaion you can start using the `@Private` annotation attributes for a fine graned access control. For instance:

```java

@MateuUI(path = "")
public class SimpleUI {

    @Submenu
    @Private(roles = {"admin","superuser"})
    ConfigMenu config;

    @PublicHome
    String msg = "Hello world";

    @PrivateHome
    String eyesOnlyMsg = "Hello Mateu";

}

```

Would make the config menu only visible for users with the `admin` or `superuser` roles. In order to know if the user has one of those roles, I need you to provide an implementation of the `MateuSecurityManager` interface. You can provide it by yourself, or you can use one of the implementations provided by Mateu. Just keep reading.

## MateuSecurityManager

As I said, you can provide an implementation of the `MateuSecurityManager` interface by yourself, or you can use one of the implementations provided by Mateu. If you want to provide the `MateuSecurityManager` implementation it by yourself, then you have to do 2 things:

- create a class which implements the interface
- create a `META-INF/services/io.mateu.security.MateuSecurityManager` file which points to your implementation class


For a sample implementation of the `MateuSecurityManager` interface please look at [https://github.com/miguelperezcolom/mateu-security/blob/master/fake/src/main/java/io/mateu/security/fake/FakeMateuSecurityManagerImpl.java](https://github.com/miguelperezcolom/mateu-security/blob/master/fake/src/main/java/io/mateu/security/fake/FakeMateuSecurityManagerImpl.java).

And this would be the content of our `META-INF/services/io.mateu.security.MateuSecurityManager` file:

```
org.example.FakeMateuSecurityManagerImpl
```

### Provided SecurityManager implementations

I have published some MateuSecurityManager implementations, so you do not actually need to write code. At the current time there are 3 available implementations:

- Htpasswd file based
- JPA based

#### Htpasswd file based

Here you should provide a htpasswd formatted file with your usernames and their encrypted passwords. You should use the `htpasswd` tool to create the file.

In order to enable it, just add the dependency to your pom.xml:

```xml

    <dependency>
      <groupId>io.mateu</groupId>
      <artifactId>security-htpasswd</artifactId>
      <version>1.0.10</version>
    </dependency>

```

Create an htpasswd file and provide its path with and `htpasswd` java property. E.g. `java -Dhtpasswd=<path to your htpasswd file> ...`. Please note that the htpasswd file could also be in the classpath, and the `htpasswd` property woudl be it's route inside the classpath.


#### JPA authentication based

Here soem authentication related entities are created, so users and passwords are kept in the database.

In order to enable it, just add the dependency to your pom.xml:

```xml

    <dependency>
      <groupId>io.mateu</groupId>
      <artifactId>security-jpa</artifactId>
      <version>1.0.10</version>
    </dependency>

```

And add the entities under the `io.mateu.mdd.core.model` package to your persistence.xml file, or add the package `io.mateu.mdd.core.model` to your SpringBoot scan.

#### OAuth

In both cases you can use the following properties to enable Oauth authentication (Github, Google or Microsoft):

```
oauthonly=false
oauth.newusersallowed=false

oauth.github.client_id=2043fd5fdff6f9986731
oauth.github.client_secret=1220c641ac37d215f79dded684476e4ebb5a6c43

oauth.google.client_id=dgdfgdfgdfg
oauth.google.client_secret=sgfdsgfdg

oauth.microsoft.client_id=dgdfgdfg
oauth.microsoft.client_secret=dsfgdfgdfg

```

If the id and secret is present for any oauth provider, then the sign in button for that provider will be visible in the login form. If the `oauthonly` is `true` the user will not be able to use his/her login and password, and only the oauth sign in buttons will be visible in the login form. 

Obviously you should change the ids and secrets for your own ones. Please note that the callback url is usually set at each application definition, in each oauth provider, so you will surely have to create an application for each UI (as they have different paths).
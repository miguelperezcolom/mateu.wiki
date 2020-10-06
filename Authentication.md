## Do it outside of Mateu

Mateu UIs are web applications, so all of the authentication mechanisms already available (http basic authentication, JAAS web filters, ...) can be used with Mateu UIs and you can do all of the authentication configuration out of Mateu. 

So, if you want to protect your whole UI, you only need to configure your http server or do it in the application server, whatever you prefer. 

## Do it inside Mateu

Please note that a default web filter is created for every Mateu UI. This web filter looks for an implementation of the `MateuSecurityManager` interface and, if found, will use it to validate your users. You can implement this interface by yourself or you can simply add the dependency for one of the provided implementations. More on this [below](#mateusecuritymanager). 

So, if you want to protect your whole UI, if you do not want to do it outside Mateu you inly need to create a class implementing the  `MateuSecurityManager` interface. 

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


This could be a sample implementation of the `MateuSecurityManager` interface:

```java

public class FakeMateuSecurityManagerImpl implements MateuSecurityManager {

    @Override
    public boolean validate(javax.servlet.http.HttpSession httpSession, String login, String password) 
      throws Throwable {
        if (!"admin".equalsIgnoreCase(login)) throw new Exception("Invalid user");
        if (!"1".equalsIgnoreCase(password)) throw new Exception("Invalid password");
        httpSession.setAttribute("__user", new UserPrincipal() {
            @Override
            public String getLogin() {
                return login;
            }

            @Override
            public List<String> getRoles() {
                return new ArrayList<>();
            }

            @Override
            public String getName() {
                return "Mateu";
            }

            @Override
            public String getEmail() {
                return "test@test.ss";
            }

            @Override
            public IResource getPhoto() {
                return null;
            }
        });
        return true;
    }

    @Override
    public String getName(javax.servlet.http.HttpSession httpSession) {
        return "Mateu";
    }

    @Override
    public UserPrincipal getPrincipal(javax.servlet.http.HttpSession httpSession) {
        return (UserPrincipal) httpSession.getAttribute("__user");
    }

    @Override
    public void set(javax.servlet.http.HttpSession httpSession, String name) {

    }

    @Override
    public boolean check(javax.servlet.http.HttpSession httpSession, Private annotation) {
        return false;
    }

    @Override
    public boolean isProfileAvailable(javax.servlet.http.HttpSession httpSession) {
        return false;
    }

    @Override
    public Object getProfile(javax.servlet.http.HttpSession httpSession) {
        return null;
    }

    @Override
    public String recoverPassword(javax.servlet.http.HttpSession httpSession, String nameOrEmail) {
        return null;
    }
}

```


And this would be the content of our `META-INF/services/io.mateu.security.MateuSecurityManager` file:

```
org.example.FakeMateuSecurityManagerImpl
```

### Provided SecurityManager implementations

I have published some MateuSecurityManager implementations, so you do not actually need to write code. At the current time there are 3 available implementations:

- Http Basic Authentication based
- JAAS based
- JPA based

#### Http Basic Authentication based

Just add the dependency to your pom.xml:

```xml

    <dependency>
      <groupId>io.mateu</groupId>
      <artifactId>security-httpbasic</artifactId>
      <version>1.0-SNAPSHOT</version>
    </dependency>

```

And configure basic http authentcation wherever (e.g. in your http server).

#### JAAS authentication based

Just add the dependency to your pom.xml:

```xml

    <dependency>
      <groupId>io.mateu</groupId>
      <artifactId>security-jaas</artifactId>
      <version>1.0-SNAPSHOT</version>
    </dependency>

```

And configure JAAS authentication in your servlet container.


#### JPA authentication based

Just add the dependency to your pom.xml:

```xml

    <dependency>
      <groupId>io.mateu</groupId>
      <artifactId>security-jpa</artifactId>
      <version>1.0-SNAPSHOT</version>
    </dependency>

```

And add the entities to your persistence.xml file, or add the package xxx to your SpringBoot scan.

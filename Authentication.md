Mateu MDD provides you with some JPA entities for supporting common tasks as authentication and file upload.

So, there exist the User and Permission classes, which you can obviously extend as needed.

Or just ignore them if you do not need authentication or if you prefer to use a different authentication mechanism.

Authentication is today used at aaplication, area and module level, and when building the menu.

So, you can say if an area is available for public access or you can control which menu options are shown depending on the user.

Please note that **by default everything is private**, so you must explicitly grant public access to your areas and modules. 

```java

package io.mateu.ui.sample.client;

import io.mateu.ui.core.client.app.AbstractArea;
import io.mateu.ui.core.client.app.AbstractModule;

import java.util.Arrays;
import java.util.List;

/**
 * Created by miguel on 9/8/16.
 */
public class ComponentsArea extends AbstractArea {

    public ComponentsArea() {
        super("Components");
    }

    public List<AbstractModule> buildModules() {
        return Arrays.asList((AbstractModule) new ComponentsModule());
    }

    @Override
    public boolean isPublicAccess() {
        return true;
    }
}

```

Later I will work on allowing you to control access at other places, so you will be able to state which objects can be seen by a user, or if can be edited or must be just shown.

You will also be able to state for example that a user or a group of users (if they have a particular permission) must see a different view of our objects.



# OAuth login

Mateu MDD supports OAuth authentication for GitHub, Google and Microsoft.

<p align="center">
  <img src="https://github.com/miguelperezcolom/mateu-mdd/blob/master/doc/images/login.png?raw=true" width="600" title="Your first run">
</p>

If you want to use it, you must provide application id and secret for each of the OAuth providers by filling the following java properties:

```

oauth.github.client_id=<your application id at github>
oauth.github.client_secret=<you application secret at github>

oauth.google.client_id=<your application id at google>
oauth.google.client_secret=<your application secret at google>

oauth.microsoft.client_id=<your application id at microsoft>
oauth.microsoft.client_secret=<your application secret at microsoft>

oauth.newusersallowed=true
oauthonly=false

```

If you are using `localhost:8080` for development, you do not need to provide them. Just use the default values provided by the archetype.

Please note the `oauth.newusersallowed` property. If not present or with a value different than `true` users need to be present in your database.

If `oauth.newusersallowed`'s value is true then a new user is created in our database when a new user authenticates with any of the OAuth providers.

If the `oauthonly`property is `true`, then only the OAuth buttons will be visible. You will not be able to enter with Mateu MDD authentication.

If you do not want to see them during development you should override the `isOAuthAllowed()` of your application to return `false`:

```java

@Caption("My simple app")
public class SimpleApp extends SimpleMDDApplication {

    ...

    @Override
    public boolean isOAuthAllowed() {
        return false;
    }

}

```




***

Continue with the manual at [project inheritance and composition](Project-inheritance-and-composition).
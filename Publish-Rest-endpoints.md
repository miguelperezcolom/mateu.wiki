At some moment you will perhaps need to expose your aaplication by using a rest api, so you can use those endpoints from a website of from another system. 

In order to publish Rest endpoints just add as many application classes as needed like the one below:

```java

package io.mateu.mdd.tester.servicios;

import io.mateu.mdd.core.rest.MateuRestApiResourceConfig;
import io.swagger.annotations.Contact;
import io.swagger.annotations.Info;
import io.swagger.annotations.SwaggerDefinition;

import javax.ws.rs.ApplicationPath;

@ApplicationPath("rest")
@SwaggerDefinition(info = @Info(
        title = "Example Service",
        description = "A simple example of rest application",
        version = "1.0.0",
        contact = @Contact(
                name = "Miguel Pérez Colom",
                email = "miguelperezcolom@gmail.com",
                url = "http://mateu.io"
        )
)
)
public class MiApp extends MateuRestApiResourceConfig {

    public String getPackagesToBeScanned() {
        return "io.mateu.mdd.tester.servicios";
    }
    
}


```

And create as many resource classes (in the packages to be scanned) as needed like the one below:


```java

package io.mateu.mdd.tester.servicios;


import io.swagger.annotations.Api;

import javax.ws.rs.GET;
import javax.ws.rs.Path;
import javax.ws.rs.Produces;
import javax.ws.rs.core.MediaType;

@Path("recurso")
@Api
public class Recurso {

    @GET
    @Produces(MediaType.TEXT_PLAIN)
    public String ping() {
        return "pong";
    }

}


```

By publishing rest endpoints in this way CORS is enabled by default. You can check http://localhost:8080/apis to see the list of published endpoints and links to view them with swagger-ui, and generate server side and client side code using swagger codegen.

![MDD](https://github.com/miguelperezcolom/mateu-mdd/blob/master/doc/images/allapis.png?raw=true)

If you follow the links you get:

![MDD](https://github.com/miguelperezcolom/mateu-mdd/blob/master/doc/images/swagger-ui.png?raw=true)

Mateu MDD uses Jersey under the hood.

Also check [https://jersey.github.io/documentation/latest/jaxrs-resources.html](https://jersey.github.io/documentation/latest/jaxrs-resources.html).

In order to publish Rest endpoints just add as many application classes as needed like the one below:

```java

package io.mateu.rest;

import io.mateu.util.CORSFilter;
import org.glassfish.jersey.server.ResourceConfig;

import javax.ws.rs.ApplicationPath;

@ApplicationPath("rest")
public class MiApp extends ResourceConfig {
    public MiApp() {

        // list of packages to scan looking for resource classes
        packages("org.foo.rest;io.mateu.mdd.rest;io.mateu.rest");

        // if you need to make calls from a different url
        register(new CORSFilter());

    }
}



```

And create as many resource classes (in the packages to be scanned) as needed like the one below:


```java

package io.mateu.rest;


import io.mateu.mdd.core.util.Helper;

import javax.ws.rs.*;
import javax.ws.rs.core.MediaType;
import java.util.Map;

/**
 * Root resource (exposed at "myresource" path)
 */
@Path("recurso")
public class Recurso {

    /**
     * Method handling HTTP GET requests. The returned object will be sent
     * to the client as "text/plain" media type.
     *
     * @return String that will be returned as a text/plain response.
     */
    @GET
    @Path("ping")
    @Produces(MediaType.TEXT_PLAIN)
    public String ping() {
        return "pong";
    }


    @POST
    @Path("check/{idUsuario}")
    @Produces(MediaType.APPLICATION_JSON)
    public Map check(Map data) {
        System.out.println("password = " + data.get("password"));
        return Helper.hashmap("nombre", "Miguel", "edad", 50);
    }

    @GET
    @Path("datos/{idUsuario}")
    @Produces(MediaType.APPLICATION_JSON)
    public Map datos(String idusuario) {
        return Helper.hashmap("nombre", "Miguel", "edad", 50);
    }

    @GET
    @Path("clases/{idUsuario}")
    @Produces(MediaType.APPLICATION_JSON)
    public Map[] clases(String idusuario) {
        return new Map[] {Helper.hashmap("nombre", "Miguel", "edad", 50)};
    }

}


```


Also check [https://jersey.github.io/documentation/latest/jaxrs-resources.html](https://jersey.github.io/documentation/latest/jaxrs-resources.html).
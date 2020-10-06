Mateu UIs are web applications, so all of the authentication mechanisms already available (http basic authentication, JAAS web filters, ...) can be used with Mateu UIs and you can do all of the authentication configuration out of Mateu. Remember Mateu UIs urls have the form `/<public|private>/<area>/<module>/<menu>/.../<option>/...` so you can easily configure any filter at the http server or application server level with any url pattern.

If your Mateu UI has both public and private parts, then there are some things you should be aware of. The first thing is that I use the first part of the url to seperate private content from public content. E.g. `/private/....` and `/public/...`. This would be the key to define your url patterns in your http server when you want to protect your application.

The second thing you should be aware of is that Mateu will add a `Login` button at the public header which, when clicked, will redirect the user to the `/login` url. In the same manner, Mateu will add a `Logout` button at the header when you are inside the private part of the UI, which will redirect the user to `/private/logout` when clicked. You should get rid of those urls and do whatever you have to do (e.g. show a login form, and a bye message).

For a basic UI protection that should be enough. If you only want to separate public from private content you can simply mark whatever part of your UI as `@Private` and resolve the authntication ouside of Mateu.

The third thing you should be aware of is that, if you want to show different menus or change some behaviors depending on the user roles, you should provide an implementation of the `MateuSecurityManager` interface.



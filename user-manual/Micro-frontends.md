Mateu is tightly related to micro services and micro frontends. We can both easily embed our UIs in any existing website (no matter how it is built) and in existing UIs defined using Mateu.

### Embedding in frontend

Mateu frontend reference implementation uses web components, so you only need to add the script and use the web component in your page. Something like this:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8" />
    <link rel="icon" type="image/svg+xml" href="/vite.svg" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>This is a demo</title>
    <script type="module" src="https://unpkg.com/mateu-ui/dist/assets/mateu.js"></script>
</head>
<body>
    <mateu-ui uiId="com.example.demoremote.ui.demoApp.DemoApp"
              baseUrl="https://explorer.mateu.io/mateu/v1">
    </mateu-ui>
</body>
</html>
```

That would embed the whole UI (including menus) in any website. If you want to embed only a form or crud you can do it with the following snippet:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8" />
    <link rel="icon" type="image/svg+xml" href="/vite.svg" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>This is a demo</title>
    <script type="module" src="https://unpkg.com/mateu-ui/dist/assets/mateu.js"></script>
</head>
<body>
    <journey-starter uiId="com.example.demoremote.ui.demoApp.DemoApp"
                     journeytypeid="forms_returnsResult"
                     baseurl="https://explorer.mateu.io/mateu/v1">
        
    </journey-starter>
</body>
</html>
``` 

In the end they are just web components, so you can place them wherever you want.

## Passing parameters from the frontend

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8" />
    <link rel="icon" type="image/svg+xml" href="/vite.svg" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>This is a demo</title>
    <script type="module" src="https://unpkg.com/mateu-ui/dist/assets/mateu.js"></script>
</head>
<body>
    
    <journey-starter uiId="com.example.demoremote.ui.demoApp.DemoApp"
                     journeytypeid="forms_returnsResult"
                     baseurl="https://explorer.mateu.io/mateu/v1"
                     key1="Hola"
                     key2="Adios"
    >
        {tenantId: '1111',profile: 'dev'}
    </journey-starter>

</body>
</html>
``` 




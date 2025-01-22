# The project

Mateu is meant to support several backend and frontends, and it needs to be reflected in the project structure.

I have divided the project in several main areas, which correspond to the root folders in the repo:

- .dev
- .devops
- .github
- .mvn
- backend
- demo
- docs
- e2e
- frontend

### .dev
Development related stuff. Mainly http test files.

### .devops
Devops related stuff. Mainly the helm charts for the demo apps.

### .github
Github workflows.

### .mvn
General maven files.

### backend
The different backend projects.

### demo
The demo app.

### docs
Placeholder for the api docs, to be published using GitHub Pages.

### e2e
End-to-end tests. A playwright project.

### frontend
The different frontend projects.

## Monorepo
The project is indeed a monorepo which is meant to contain several projects (maven, dotnet, frontend, ...).


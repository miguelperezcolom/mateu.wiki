The explorer app for demoing Mateu is available at https://snazzy-axolotl-972053.netlify.app

Here we will check what's the setup for that server (the good old way with no docker!).

## Architecture

- Netlify CDN for deploying an static website from https://github.com/miguelperezcolom/mateu-explorer-dist
- Npm CDNs for deploying the latest version of the javascript from https://unpkg.com/mateu-ui/dist/assets/mateu.js
- The cheapest server from Hetzner for running our java app for the demo
- DNS managed in GoDaddy for pointing explorer.mateu.io to the server running the java app

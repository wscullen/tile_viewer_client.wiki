* Chokidar file watcher on Linux runs out of files to watch
https://stackoverflow.com/a/56156015


* when developing and running the application with `yarn start`, you will need a dev-app-update.yml file so that electron-builder auto update process doesn't throw an error. An example dev-app-update.yml is shown below:
```
owner: sscullen
repo: tile_viewer
token: <gh person access token here>
provider: github
```
* while developing, the react and redux extensions are attempted to be loaded, you will need to install chromium and the appropriate extensions from the Chrome Web Store
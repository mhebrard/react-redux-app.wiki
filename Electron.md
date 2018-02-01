Electron allows to develop a desktop application with the technologies of the web. Our goal here is to develop a common code-base between web app and desktop app.
We will now run our app in two environments (web or desktop). The library [Foreman](https://github.com/ddollar/foreman) will help us to manage the profiles. 

## Setup

* stop the server to take hand back in the console

* install foreman command line

~~~
npm i -g foreman
~~~

* install electron dependencies

~~~
npm i -D electron
npm i -D electron-builder
npm i -D electron-react-devtools
npm i -D electron-redux-devtools
~~~

* configure the app
* modif in `/package.json`

~~~
"description": "React Redux Electron App",
"author": {
  "name": "Maxime HEBRARD",
  "email": "maxime.hebrard@gmail.com",
  "url": "https://github.com/mhebrard"
},
"homepage": "./",
"main": "public/electron.js",
"build": {
  "appId": "com.electron-react-redux-app",
  "win": {
    "target": "nsis"
  },
  "directories": {
    "buildResources": "assets"
  }
},
~~~
~~~
"scripts": {
    "start": "nf start -p 3000",
    "build": "react-scripts build",
    "test": "xo && react-scripts test --env=jsdom",
    "eject": "react-scripts eject",
    "electron": "electron .",
    "electron-start": "node src/start-react",
    "react-start": "react-scripts start",
    "pack": "build --dir",
    "dist": "npm run build && build",
    "postinstall": "install-app-deps"
  },
~~~

* setup foreman
* create Procfile

~~~
cd ../../
touch Procfile
~~~

* code in `/Procfile`

~~~
react: npm run react-start
electron: npm run electron-start
~~~

## Electron

* create electron.js

~~~
cd public/
touch electron.js
~~~

* code in `/public/electron.js`

~~~
const electron = require('electron');
const path = require('path');
const url = require('url');

const app = electron.app;
const BrowserWindow = electron.BrowserWindow;

let mainWindow;

function createWindow() {
  mainWindow = new BrowserWindow({width: 800, height: 600});

  mainWindow.loadURL(
    process.env.ELECTRON_START_URL ||
    url.format({
      pathname: path.join(__dirname, '/../build/index.html'),
      protocol: 'file:',
      slashes: true
    }),
  );

  mainWindow.on('closed', () => {
    mainWindow = null;
  });
}

app.on('ready', createWindow);

app.on('window-all-closed', () => {
  if (process.platform !== 'darwin') {
    app.quit();
  }
});

app.on('activate', () => {
  if (mainWindow === null) {
    createWindow();
  }
});
~~~

* create file start-react.js

~~~
cd ../src/
touch start-react.js
~~~

* code in `/src/start-react.js`

~~~
const net = require('net');
const childProcess = require('child_process');

const port = process.env.PORT ? process.env.PORT - 100 : 3000;

process.env.ELECTRON_START_URL = `http://localhost:${port}`;

const client = new net.Socket();

let startedElectron = false;
const tryConnection = () => {
  client.connect({port}, () => {
    client.end();
    if (!startedElectron) {
      console.log('starting electron');
      startedElectron = true;
      const exec = childProcess.exec;
      exec('npm run electron');
    }
  });
};

tryConnection();

client.on('error', () => {
  setTimeout(tryConnection, 1000);
});
~~~

* Handling the devtools
* modify `/src/store.js`

~~~
// Addons
const enhancers = [];
const middleware = [thunk];

// DevTools
const devTools = window.__REDUX_DEVTOOLS_EXTENSION__ && window.__REDUX_DEVTOOLS_EXTENSION__();
if (devTools !== undefined) {
  enhancers.push(devTools);
}
console.log('activate react devtools:', 'require(\'electron-react-devtools\').install()');
console.log('activate redux devtools:', 'require(\'electron-redux-devtools\').install()');
~~~

## Fav-icon

> see [source](https://www.christianengvall.se/electron-app-icons/)

* create icons folder

~~~
cd ../
mkdir assets
cd assets
mkdir icons
~~~

* create an 1024x1024 PNG
* go to [iconvert](https://iconverticons.com/online/) and drag your image
* save all ICO, ICNS, PNG files
* put ICO file in `/assets` directory
* put ICNS file in `/assets` directory
* unzip PNGs files in `/assets/icons` directory

* copy ICO file in `/public`
* rename the file `favicon.ico`

* modify in `/public/manifest.json`

~~~
"icons": [
  {
    "src": "assets/icons",
    "sizes": "64x64 32x32 24x24 16x16",
    "type": "image/x-icon"
  }
]
~~~

* start the server

~~~
npm start
~~~

> in the browser you can see the previous elements
> the favicon has changed (`/public/favicon.ico`)
> in addition, a window is open with the desktop version of the App

## Build

* build the web version

~~~
npm run build
~~~

> the web app production version is created in `/build` directory

* build the desktop version (unpacked)

~~~
npm run pack
~~~

> the desktop app unpacked version is created in `/dist` directory

* build the desktop version (packed)

~~~
npm run dist
~~~

> web app (`/build`) and desktop app (`/dist`) are created.
> in addition the desktop version is packed in a single .exe file
# Create a Javascript / React / Redux / Electron App

* [[Setup]]
* [[React Component]]
* [[Routing]]
* [[Redux]]
* [[AJAX]]
* [[Electron]]
* [[A-Frame]]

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

## Run

* run dev version of both web and electron

~~~
npm start
~~~

* run dev version of web only

~~~
npm run react-start
~~~

* run dev version of electron only

~~~
npm run electron-start
~~~

**THE END**
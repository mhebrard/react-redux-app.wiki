# Create a Javascript / React / Redux / Electron App

* [[Setup]]
* [[React Component]]
* [[Routing]]
* [[Redux]]
* [[AJAX]]
* [[Electron]]
* [[A-Frame]]

## npm scripts
### Dev

* start dev version of both web and standalone apps.

~~~
npm start
~~~

> a web page is opened and the desktop app is launched

* start dev version of web app

~~~
npm run react-start
~~~ 

> a web page is opened

* start dev version of standalone app.

~~~
npm run electron-start
~~~

> the desktop app is launched

### Prod

* build prod version of web app

~~~
npm run build
~~~

> the prod version of web app is created in `/build` directory

* build prod version of standalone app (unpacked)

~~~
npm run pack
~~~

> the unpacked version of desktop app is created in `/dist` directory

### Dist

* build prod version of both web app and standalone app (packed)

~~~
npm run dist
~~~

> web app (`/build`) and desktop app (`/dist`) are created.
> in addition the desktop version is packed in a single .exe file

* deploy web version on github gh-pages

~~~
npm run deploy
~~~

> the prod version of web app is upload on gh-pages.

**THE END**
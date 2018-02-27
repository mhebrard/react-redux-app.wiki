## Before starting

* install Chrome extension React Developer Tools
* install Chrome extension Redux DevTools
* install [Git Bash](https://git-scm.com/)
* install [Node](https://nodejs.org/en/)
* install [Atom](https://atom.io/)
* install linter-xo

> in Atom / Settings / Install
> search for 'linter-xo'
> install

* install xo command line

~~~
npm i -g xo
~~~

## Create the app
* install npm package [create react app](https://github.com/facebookincubator/create-react-app)

~~~
npm i -g create-react-app
~~~

* go to the parent folder of your app
* create react app

> a root folder is created, with the name of your app, and the initial files architecture is setup

~~~
create-react-app react-redux-app
~~~

* go to the project

~~~
cd react-redux-app
~~~

* open the project in your text editor

~~~
atom .
~~~

## Lint the code

* enable linter-xo for your project

> create-react-app do not fit with linter-xo rules
> but you may like it

~~~
xo --init
~~~

* add linter-xo packages for react

~~~
npm i -D eslint
npm i -D eslint-plugin-react
npm i -D eslint-config-xo-react
~~~

* customize some xo rules
* code in `/package.json`

~~~
  },
  "xo": {
    "extends": "xo-react",
    "space": 2,
    "env": [
      "browser",
      "node"
    ]
  }
}
~~~

* lint the react app
* modif in `/src/App.css`

> rename as `app.css`

~~~
.app {
  text-align: center;
}

.app-logo {
  animation: app-logo-spin infinite 20s linear;
  height: 80px;
}

.app-header {
  background-color: #222;
  height: 150px;
  padding: 20px;
  color: white;
}

.app-title {
  font-size: 1.5em;
}

.app-intro {
  font-size: large;
}

@keyframes app-logo-spin {
  from { transform: rotate(0deg); }
  to { transform: rotate(360deg); }
}
~~~

* modif in `/src/App.js`

> rename as `app.js`

~~~
import React from 'react';
import logo from './logo.svg';
/* eslint-disable import/no-unassigned-import */
import './app.css';
/* eslint-enable */

class App extends React.Component {
  render() {
    return (
      <div className="app">
        <header className="app-header">
          <img src={logo} className="app-logo" alt="logo"/>
          <h1 className="app-title">
            Welcome to React
          </h1>
        </header>
        <p className="app-intro">
          To get started, edit&nbsp;
          <code>
            src/app.js
          </code>
          &nbsp;and save to reload.
        </p>
      </div>
    );
  }
}

export default App;
~~~

 * modif in `/src/App.test.js`

> rename as `app.test.js`

~~~
/* global it */
import React from 'react';
import ReactDOM from 'react-dom';
import App from './app';

it('renders without crashing', () => {
  const div = document.createElement('div');
  ReactDOM.render(<App/>, div);
  ReactDOM.unmountComponentAtNode(div);
});
~~~

 * modif in `/src/index.js`

~~~
import React from 'react';
import ReactDOM from 'react-dom';
import App from './app';
import registerServiceWorker from './register-service-worker';
/* eslint-disable import/no-unassigned-import */
import './index.css';
/* eslint-enable */

ReactDOM.render(<App/>, document.getElementById('root'));
registerServiceWorker();
~~~

* modif in `/src/registerServiceWorker.js`

> rename as `register-service-worker.js`

~~~
[l.79] .catch(err => {
      console.error('Error during service worker registration:', err);
    });
~~~

* start the server

~~~
npm start
~~~

> in the browser you can see the react logo, welcome to react and the first message.

## Deploy
We can add a script to automatically build the app and upload the prod version on github gh-pages

* stop the server to take hand back in the console

* install the dependencies

~~~
npm i -D gh-pages
~~~

* add the script
* modif in `/packages.json`

~~~
"scripts": {
...
  "deploy": "npm run build && gh-pages -d build"
}
~~~

* deploy the web app on github.io

~~~
npm run deploy
~~~

> see [github help](https://help.github.com/articles/configuring-a-publishing-source-for-github-pages/) to configure your webpage
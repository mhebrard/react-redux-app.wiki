# Create a Javascript / React / Redux App

## Before starting

* install Chrome extension React Developer Tools
* install Chrome extension Redux DevTools
* install [Node](https://nodejs.org/en/)
* install npm package [create react app](https://github.com/facebookincubator/create-react-app)

~~~
npm i -g create-react-app
~~~

* install [Atom](https://atom.io/)
* install linter-xo

> in Atom / Settings / Install
> search for 'linter-xo'
> install

* install xo command line
~~~
npm i -g xo
~~~

## Setup
### Create the app

* go to the parent folder of your app
* create react app

> a root folder is created, with the name of your app, and the initial files architecture is setup

~~~
create-react-app react-redux-app
~~~

### Add dependencies

* go to the project

~~~
cd react-redux-app
~~~

* add react and redux packages to the project

> react-router-redux is not compatible with last version of react-router. 
> So for now we grab v2.8.0 as suggest in [Redux doc](http://redux.js.org/docs/advanced/UsageWithReactRouter.html)

~~~
npm i -S prop-types
npm i -S redux
npm i -S react-redux
npm i -S react-router@^2.8.0
npm i -S react-router-redux
npm i -S superagent
~~~

* add linter-xo packages for react

~~~
npm i -D eslint
npm i -D eslint-plugin-react
npm i -D eslint-config-xo-react
~~~

* enable linter-xo for your project

> create-react-app do not fit with linter-xo rules
> but you may like it

~~~
xo --init
~~~

### Start coding

* open the project in your text editor

~~~
atom .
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
import React, {Component} from 'react';
import logo from './logo.svg';
/* eslint-disable import/no-unassigned-import */
import './app.css';
/* eslint-enable */

class App extends Component {
  render() {
    return (
      <div className="app">
        <div className="app-header">
          <img src={logo} className="app-logo" alt="logo"/>
          <h2>Welcome to React</h2>
        </div>
        <p className="app-intro">
          To get started, edit <code>src/app.js</code> and save to reload.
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
import React from 'react';
import ReactDOM from 'react-dom';
import App from './app';

it('renders without crashing', () => {
  const div = document.createElement('div');
  ReactDOM.render(<App/>, div);
});

----------
~~~
* tips for css

~~~
/* eslint-disable import/no-unassigned-import */
import './app.css';
/* eslint-enable */
~~~

* start the server

~~~
npm start
~~~

## React

### First components
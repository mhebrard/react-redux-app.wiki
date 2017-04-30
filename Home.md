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
~~~

 * modif in `/src/index.js

~~~
import React from 'react';
import ReactDOM from 'react-dom';
import App from './app';
/* eslint-disable import/no-unassigned-import */
import './index.css';
/* eslint-enable */

ReactDOM.render(
  <App/>,
  document.getElementById('root')
);
~~~

* start the server

~~~
npm start
~~~

> in the browser you can see the react logo, welcome to react and the first message.

## React
### First components

* create `/src/components` directory

~~~
cd src/
mkdir components
~~~

* creates a Main component

~~~
cd components
touch main.js
~~~

* code in `/src/components/main.js`

~~~
import React from 'react';

const Main = () => (
  <div>
    <h2>
      React Main Component
    </h2>
  </div>
);

export default Main;
~~~

* add Main component in you app
* modif in `/src/app.js`

~~~
import Main from './components/main';
~~~
~~~
<p className="app-intro">
  To get started, edit <code>src/app.js</code> and save to reload.
</p>
<Main/>
~~~

> In the browser you see the react logo and the text from Main component

### Routing

* create some other components

~~~
touch button.js todo-app.js
~~~

* code in `/src/components/button.js`

~~~
import React from 'react';
import {Link} from 'react-router';

const Button = () => (
  <Link to="/todoapp">
    <button>
      Todo App
    </button>
  </Link>
);

export default Button;
~~~

* code in `/src/components/todo-app.js`

~~~
import React from 'react';

const TodoApp = () => (
  <div>
    This is my TODOs
  </div>
);

export default TodoApp;
~~~

* prepare Main component to manage the links and have children components
* modif in `/src/components/main.js`

~~~
import {Link} from 'react-router';
import PropTypes from 'prop-types';
~~~
~~~
const Main = ({children}) => (
  <div>
    <h2>
      <Link to="/">
        React Main Component
      </Link>
    </h2>
    {React.cloneElement(children)}
  </div>
);
~~~
~~~
Main.propTypes = {
  children: PropTypes.element.isRequired
};
~~~

* prepare App component to pass the children
* modify `/src/app.js`

~~~
<Main {...this.props}/>
~~~

* create router

~~~
cd ../
touch router.js
~~~

* code in `/src/router.js`

~~~
import React from 'react';
import {Router, Route, IndexRoute, browserHistory} from 'react-router';
import App from './app';
import Button from './components/button';
import TodoApp from './components/todo-app';

const defaultRouter = (
  <Router history={browserHistory}>
    <Route path="/" component={App}>
      <IndexRoute component={Button}/>
      <Route path="/todoapp" component={TodoApp}/>
    </Route>
  </Router>
);

export default defaultRouter;
~~~

* prepare Index to use the Router component
* modif in `/src/index.js`

~~~
import Router from './router';
~~~
~~~
ReactDOM.render(
  Router,
  document.getElementById('root')
);
~~~

* add a bit of CSS
* modif in `index.css`

~~~
button {
  cursor: pointer;
}
~~~

> In the Browser you see the home page with the Main component and the Button component.
> Click on the link in Button component change URL and display the TodoList component
> Click on Main component title go back to the Home page with Button component
> Browser navigation back and forward works fine.
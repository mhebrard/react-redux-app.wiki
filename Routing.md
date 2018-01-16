Here we will implement a routing system. Redux store will be the source of truth for your data and React Router will be the source of truth for your URL.

* stop the server to take hand back in the console
* install npm package react router

~~~
npm i -S react-router-dom
~~~

## Root Component
For the routing to be effective, we need to wrap the App component inside a Root component

* create Root component

~~~
cd ../
touch root.js
~~~

* code in `/src/root.js`

~~~
import React from 'react';
import {BrowserRouter as Router, Route} from 'react-router-dom';
import App from './app';

const Root = () => (
  <Router>
    <Route path="/" component={App}/>
  </Router>
);

export default Root;
~~~

* make Root component the first component render by our application
* modif in `/src/index.js`

~~~
// Import App from './app';
import Root from './root';
~~~
~~~
ReactDOM.render(<Root/>, document.getElementById('root'));
~~~

* start the server

~~~
npm start
~~~

> in the browser you can see the react header, the main wrapper and a red square.

> If you inspect the page with React plugin, you can see the module architecture.

## Menu Component
To navigate through the different routes we need a Menu component

* stop the server to take hand back in the console
* create Menu module folder

~~~
mkdir menu
cd menu/
touch index.js
touch component.js
touch styles.css
~~~

* code in /src/menu/index.js

~~~
import component from './component';

export default component;
~~~

* code in /src/menu/component.js

~~~
import React from 'react';
import {Link} from 'react-router-dom';
/* eslint-disable import/no-unassigned-import */
import './style.css';
/* eslint-enable */

class Menu extends React.Component {
  render() {
    return (
      <div className="menu">
        <ul>
          <li>
            <Link to="/">
              Home
            </Link>
          </li>
          <li>
            <Link to="/square">
              Square
            </Link>
          </li>
        </ul>
      </div>
    );
  }
}

export default Menu;
~~~

* code in `/src/menu/style.css`

~~~
/* Add a background and disable chip */
.menu ul {
    padding: 10px 16px;
    list-style: none;
    background-color: #eee;
}

/* Format list inline */
.menu ul li {
    display: inline;
    font-size: 18px;
}

/* Add a slash symbol (/) before/behind each list item */
.menu ul li+li:before {
    padding: 8px;
    color: black;
    content: "/\00a0";
}

/* Disable underline */
.menu ul li a {
    text-decoration: none;
}

/* Add a color on mouse-over */
.menu ul li a:hover {
    color: #666;
    text-decoration: underline;
}
~~~

* Update Main component to display Menu component and react to the route
* modif in `/src/main/component.js`

~~~
import {Route} from 'react-router-dom';
import Menu from '../menu';
~~~
~~~
return (
  <div className="main">
    <h1>
      My Main Wrapper
    </h1>
    <Menu/>
    <Route path="/square" component={Square}/>
  </div>
);
~~~

* start the server

~~~
npm start
~~~

> in the browser you can see the react header, the main wrapper and the menu.

> If you click on "Square", the URL changes and the red square appears.
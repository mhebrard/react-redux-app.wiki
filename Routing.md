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

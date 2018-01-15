## Main Component
Each react component is encapsulated in a module folder that could be composed by a component, a container, a reducer and a list of actions specific to this component. An index will expose the needed element to the application.

To ease of customization we will let App component as initial wrapper and create a Main component that the entry point of our specific application.

* stop the server to take hand back in the console
* create Main module folder

~~~
cd src/
mkdir main
cd main/
touch index.js
touch component.js
~~~

* code in `/src/main/index.js`

~~~
import component from './component';

export default component;
~~~

* code in `/src/main/component.js`

~~~
import React from 'react';

class Main extends React.Component {
  render() {
    return (
      <div className="main">
        <h1>
          My Main Wrapper
        </h1>
      </div>
    );
  }
}

export default Main;
~~~

* use the component in your app
* modif in `src/app.js`

~~~
import Main from './main';
~~~
~~~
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
    <Main/>
  </div>
);
~~~

* start the server

~~~
npm start
~~~

> in the browser you can see the react header and the title "My Main Wrapper".
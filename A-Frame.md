A-Frame is a web framework for building virtual reality experiences

* stop the server to take hand back in the console
* install dependencies

~~~
npm i -S aframe
npm i -S aframe-react
~~~

## Component

* create Aframe module folder

~~~
cd ../src
mkdir aframe
cd aframe/
touch index.js
touch component.js
~~~

* code in `/src/aframe/component.js`

~~~
import React from 'react';
import {Entity, Scene} from 'aframe-react';
/* eslint-disable import/no-unassigned-import */
import 'aframe';
/* eslint-enable */

class Aframe extends React.Component {
  render() {
    return (
      <Scene>
        <Entity
          primitive="a-box"
          color="red"
          position="0 4 -5"
          rotation="45 45 45"
        />
      </Scene>
    );
  }
}

export default Aframe;
~~~

* code in `/src/aframe/index.js`

~~~
import component from './component';

export default component;
~~~

## Route

* add a button in the menu for Aframe module
* modif in `src/menu/component.js`

~~~
<li>
  <Link to="/aframe">
    A-Frame
  </Link>
</li>
~~~

* include Aframe module in the routes of Main module
* modif in `src/main/component.js`

~~~
import Aframe from '../aframe';
~~~
~~~
return (
  <div className="main">
    <h1>
      My Main Wrapper
    </h1>
    <Menu/>
    <Route path="/square" component={Square}/>
    <Route path="/pokemon" component={Pokemon}/>
    <Route path="/aframe" component={Aframe}/>
  </div>
);
~~~

* start the server

~~~
npm run react-start
~~~

> in the browser you can see the previous elements
> click on the button "A-Frame" in the menu
> You see a red cube on the screen
> You can move (the camera) front, back, left, right using w,a,s,d and rotate using mouse + right click
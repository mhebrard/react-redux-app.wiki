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

## Interactions
We will synchronize the color of the cube with the color of the square, and trigger a rotation on click on the cube

* stop the server to take hand back in the console
* install dependencies

~~~
npm i -S aframe-animation-component
~~~

* create container to link Square module's color

~~~
touch container.js
~~~

* code in `/src/aframe/container.js`

~~~
import {connect} from 'react-redux';
import * as s from '../selectors';
import Component from './component';

const mapStateToProps = state => ({
  color: s.colorSelector(state)
});

const mapDispatchToProps = () => ({
});

const Container = connect(
  mapStateToProps,
  mapDispatchToProps
)(Component);

export default Container;
~~~

* expose the container to the App
* modif in `/src/aframe/index.js`

~~~
import container from './container';

export default container;
~~~

* display the color and add the on click event
* modif in `/src/aframe/component.js`

~~~
import PropTypes from 'prop-types';
~~~
~~~
import 'aframe-animation-component';
~~~
~~~
render() {
    // Import variable from props
    const {color} = this.props;
    // Scene cursor: trigger event from both Gaze and Mouse
    // Need an explicit camera entity to add the gaze
    return (
      <Scene cursor="rayOrigin: mouse">
        <Entity
          primitive="a-box"
          color={color}
          position="0 4 -5"
          rotation="45 45 45"
          animation__rotate="property: rotation; to: 405 405 405; dur: 3000; startEvents: click"
        />

        <Entity id="camera" primitive="a-camera" position="0 0 0">
          <Entity primitive="a-cursor" animation__click={{property: 'scale', startEvents: 'click', from: '0.1 0.1 0.1', to: '1 1 1', dur: 150}}/>
        </Entity>
      </Scene>
    );
  }
~~~
~~~
Aframe.propTypes = {
  color: PropTypes.string
};

Aframe.defaultProps = {
  color: '#800080'
};
~~~

* start the server

~~~
npm run react-start
~~~

> in the browser you can see the previous elements
> click on the button "A-Frame" in the menu
> The cube has the same color as the square (Square module)
> on click on the cube, both from mouse of from Gaze, the cube rotate
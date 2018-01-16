The main benefit of redux is that our app have a unique store that describe its state. The only way to modify the state is through actions. Each action is dispatched to reducers that update the modules. One unique flow that ensure state consistency.

* stop the server to take hand back in the console
* install redux dependencies

~~~
npm i -S redux
npm i -S react-redux
npm i -S prop-types
~~~

## Actions and reducers
Each module can manage its own set of actions and reducers. In our example, the module Square will manage it's color

* create Square action and reducer

~~~
cd ../square/
touch action-types.js
touch actions.js
touch reducer.js
~~~

* code in `/src/square/action-types.js`

~~~
export const SWITCH_COLOR = 'square/SWITCH_COLOR';
export const OTHER = 'square/OTHER';
~~~

* code in `/src/square/actions.js`

~~~
import * as t from './action-types';

// Pick a random color in the list below
const colors = ['red', 'orange', 'yellow', 'green', 'blue'];
export function switchColor() {
  return {
    type: t.SWITCH_COLOR,
    payload: colors[Math.floor(Math.random() * colors.length)]
  };
}

// Action template
export function other() {
  return {
    type: t.OTHER,
    payload: {}
  };
}
~~~

* code in `/src/square/reducer.js`

~~~
import * as t from './action-types';

const defaultState = {
  color: 'red'
};

const reducer = (state = defaultState, action) => {
  switch (action.type) {
    case t.SWITCH_COLOR:
      return {...state
        color: action.payload};
    default:
      return state;
  }
};

export default reducer;
~~~

* expose the reducer to the app
* modif in `/src/square/index.js`

~~~
import reducer from './reducer';

export {reducer};
~~~

## Store
Redux app has a unique store and a unique root reducer. The root reducer can be a composition of sub reducers.
In addition, to access the store we will use selectors, shortcut function to get sub-state.

* create Root Reducer and Store

~~~
cd ../
touch reducer.js
touch selectors.js
touch store.js
~~~

* code in `/src/reducer.js`

~~~
import {combineReducers} from 'redux';
// Reducers
import {reducer as square} from './square';

const rootReducer = combineReducers({
  square
});

export default rootReducer;
~~~

* code in `/src/selectors.js`

~~~
// Square
export const colorSelector = state => state.square.color;
// Global
export const selector = state => state;
~~~

* code in `src/store.js`

~~~
import {createStore, applyMiddleware, compose} from 'redux';
import rootReducer from './reducer';

// State
const defaultState = {};

// Addons
const enhancers = [];
const middleware = [];

// DevTools
if (process.env.NODE_ENV === 'development') {
  const devToolsExtension = window.devToolsExtension;

  if (typeof devToolsExtension === 'function') {
    enhancers.push(devToolsExtension());
  }
}

// Compose Addons
const composedEnhancers = compose(
  applyMiddleware(...middleware),
  ...enhancers
);

// Final Store
const store = createStore(
  rootReducer,
  defaultState,
  composedEnhancers
);

export default store;
~~~

* provide the store to the application
* modif in `src/root.js`

~~~
import {Provider} from 'react-redux';
import store from './store';
~~~
~~~
return (
  <Provider store={store}>
    <div className="app">
      <header className="app-header">
        <img src={logo} className="app-logo" alt="logo"/>
        <h1 className="app-title">
          Welcome to React
        </h1>
      </header>
      <Main/>
    </div>
  </Provider>
);
~~~

## Container
Now that we have a unique store and some defined actions, we can distinguish:

> react components, renderer, that are not aware of the global state. They just manage the display of their properties.

> react containers, data handler, that connect the global state, manage the logic, and feed the components' properties.

* create Square container

~~~
cd square/
touch container.js
~~~

* code in `/src/square/container.js`

~~~
import {connect} from 'react-redux';
import * as s from '../selectors';
import * as a from './actions';
import Component from './component';

const mapStateToProps = state => ({
  color: s.colorSelector(state)
});

const mapDispatchToProps = dispatch => ({
  handleClick: () => {
    dispatch(a.switchColor());
  }
});

const Container = connect(
  mapStateToProps,
  mapDispatchToProps
)(Component);

export default Container;
~~~

* modif in `src/square/component.js`

~~~
import PropTypes from 'prop-types';
~~~
~~~
class Square extends React.Component {
  render() {
    // Import variable from props
    const {color, handleClick} = this.props;
~~~
~~~
Square.propTypes = {
  color: PropTypes.string,
  handleClick: PropTypes.func
};

Square.defaultProps = {
  color: '#000',
  handleClick: () => {
    console.log('click');
  }
};
~~~

* modify `src/square/index.js`

~~~
// Import component from './component';
import container from './container';
~~~
~~~
export default container;
~~~

* start the server

~~~
npm start
~~~

> in the browser you can see the react logo, welcome to react, the title "My Main Wrapper" and the menu.

> on click on "Square" a red square appears.
 
> on click on the square, its color changes.
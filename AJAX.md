When we need to deal with asynchronous data flow, we need specific actions to handle the request status. Redux use Middleware for handle that. Middleware consume actions and re-dispatch actions to the reducers. We first need an action that send the request (FETCH). Then the App need to listen for the response and trigger new actions depending of the status of the response (SUCCESS or FAILURE).

* stop the server to take hand back in the console
* install dependencies

~~~
npm i -S axios
npm i -S redux-thunk
~~~

* add thunk in the data flow
* modif in `/src/store.js`

~~~
import thunk from 'redux-thunk';
~~~
~~~
const middleware = [thunk];
~~~

## Request

We will use [pokeAPI](https://pokeapi.co/) as example

* create Pokemon module folder

~~~
mkdir pokemon
cd pokemon/
touch action-types.js
touch actions.js
touch index.js
touch reducer.js
~~~

* code in `/src/pokemon/action-types.js`

~~~
export const FETCH = 'pokemon/FETCH';
export const SUCCESS = 'pokemon/SUCCESS';
export const FAILURE = 'pokemon/FAILURE';
~~~

* code in `/src/pokemon/actions.js`

~~~
import request from 'axios';
import * as t from './action-types';

// Request manager
export function requestPokemon() {
  return dispatch => {
    // Notification
    dispatch({type: t.FETCH, payload: null});
    return fetchPokemon().then(
      response => {
        dispatch({type: t.SUCCESS, payload: {response}});
      },
      error => {
        dispatch({type: t.FAILURE, payload: {error}});
      }
    );
  };
}

// Request manager template
export function requestOther() {
  // Notification
  // dispatch();
  // return fetch.then(
  // response => {
  //  dispatch({type: t.SUCCESS, payload: {response}});
  // },
  // error => {
  //  dispatch({type: t.FAILURE, payload: {error}});
  // }
  // )
}

// API Call
function fetchPokemon() {
  const url = 'http://pokeapi.co/api/v2/pokemon';
  const method = 'get'; // Or 'post'
  // Get params are an object: query.params={key: value}
  // Post data are an object: query.data= {key: value}
  const query = {method, url, crossdomain: true}; // Add param or data
  // Query
  return request(query);
}
~~~

* code in `/src/pokemon/reducer.js`

~~~
import * as t from './action-types';

const defaultState = {
  items: {}
};

const reducer = (state = defaultState, action) => {
  switch (action.type) {
    case t.SUCCESS: {
      const data = action.payload.response.data;
      const items = data.results.map(p => {
        // Extract pokemon id
        const id = p.url.match(/\/([0-9]*)\/$/)[1];
        // Simple pokemon object
        return {num: id, name: p.name, url: p.url};
      });
      // Erase previous list with new
      return {...state,
        items,
        previous: data.previous,
        next: data.next
      };
    }
    default:
      return state;
  }
};

export default reducer;
~~~

* expose the reducer to the App
* code in `src/pokemon/index.js`

~~~
import reducer from './reducer';

export {reducer};
~~~

* connect reducer to the App
* modif in `src/reducer.js`

~~~
import {reducer as pokemon} from './pokemon';
~~~
~~~
const rootReducer = combineReducers({
  pokemon,
  square
});
~~~

* add a selector
* modif in `src/selectors.js`

~~~
// Pokemon
export const pokemonListSelector = state => state.pokemon.items;
export const pokemonNextSelector = state => state.pokemon.next;
export const pokemonPreviousSelector = state => state.pokemon.previous;
~~~

## Display

* create component files

~~~
touch component.js
touch container.js
~~~

* code in `/src/pokemon/component.js`

~~~
import React from 'react';
import PropTypes from 'prop-types';

class Pokemon extends React.Component {
  render() {
    // Import properties
    const {first, items, next, previous, handleClick} = this.props;
    // CSS Style for React
    const cssDiv = {
      textAlign: 'left'
    };
    // Template
    return (
      <div style={cssDiv}>
        <button type="button" onClick={handleClick({first})}>
          Request !
        </button>
        <ul>
          {items.map(item => {
            return (
              <li key={item.num}>
                <a href={item.url}>
                  {item.num}
                  &nbsp; - &nbsp;
                  {item.name}
                </a>
              </li>
            );
          })}
        </ul>
        <button type="button" onClick={handleClick({previous})}>
          prev
        </button>
        <button type="button" onClick={handleClick({next})}>
          next
        </button>
      </div>
    );
  }
}

export default Pokemon;

Pokemon.propTypes = {
  first: PropTypes.string,
  items: PropTypes.arrayOf(PropTypes.shape({
    num: PropTypes.number.isRequired,
    name: PropTypes.string.isRequired,
    url: PropTypes.string.isRequired
  }).isRequired),
  next: PropTypes.string,
  previous: PropTypes.string,
  handleClick: PropTypes.func
};

Pokemon.defaultProps = {
  first: '',
  items: [
    {
      num: 0,
      name: 'initiate',
      url: ''
    }
  ],
  next: '',
  previous: '',
  handleClick: () => {
    console.log('click');
  }
};
~~~

* connect component to store with a container
* code in `/src/pokemon/container.js`

~~~
import {connect} from 'react-redux';
import * as s from '../selectors';
import * as a from './actions';
import Component from './component';

const mapStateToProps = state => ({
  items: s.pokemonListSelector(state),
  next: s.pokemonNextSelector(state),
  previous: s.pokemonPreviousSelector(state),
  first: 'https://pokeapi.co/api/v2/pokemon'
});

const mapDispatchToProps = dispatch => ({
  handleClick: url => {
    dispatch(a.requestPokemon(url));
  }
});

const Container = connect(
  mapStateToProps,
  mapDispatchToProps
)(Component);

export default Container;
~~~

* expose container to the App
* code in `/src/pokemon/index.js`

~~~
import container from './container';
~~~
~~~
export default container;
~~~

* add a button in the menu for Pokemon module
* modif in `src/menu/component.js`

~~~
<li>
  <Link to="/pokemon">
    Pokemon
  </Link>
</li>
~~~

* include Pokemon module in the routes of Main module
* modif in `src/main/component.js`

~~~
import Pokemon from '../pokemon';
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
  </div>
);
~~~

* start the server

~~~
npm start
~~~

> in the browser you can see the react logo, welcome to react, the title "My Main Wrapper", a red square and a request button.
> on click on the button, a list of pokemon will be displayed.
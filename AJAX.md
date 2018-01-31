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
import * as s from '../selectors';
import * as t from './action-types';

// Request manager
export function requestPokemon(mode) {
  return (dispatch, getState) => {
    // Select url
    let url;
    switch (mode) {
      case 'prev':
        url = s.pokemonPreviousSelector(getState());
        break;
      case 'next':
        url = s.pokemonNextSelector(getState());
        break;
      default:
        url = 'https://pokeapi.co/api/v2/pokemon';
    }
    // Notification
    dispatch({type: t.FETCH, payload: url});
    // Request
    return fetchPokemon(url).then(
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
function fetchPokemon(url) {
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
  items: [],
  previous: null,
  next: null
};

const reducer = (state = defaultState, action) => {
  switch (action.type) {
    case t.SUCCESS: {
      const data = action.payload.response.data;
      const items = data.results.map(p => {
        // Extract pokemon id
        const id = p.url.match(/\/([0-9]*)\/$/)[1];
        // Simple pokemon object
        return {num: Number(id), name: p.name, url: p.url};
      });
      // Erase previous list with new
      return {...state,
        items,
        previous: data.previous,
        next: data.next
      };
    }
    case t.FAILURE: {
      const error = action.payload.error;
      // Fake item to display error
      let name = 'ERROR';
      if (error.message) {
        name = error.message;
      }
      const items = [
        {num: 0, name, url: ''}
      ];

      return {...state,
        items,
        previous: null,
        next: null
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
    const {items, handleNext, handlePrevious, handleRequest} = this.props;
    // CSS Style for React
    const cssDiv = {
      textAlign: 'left',
      display: 'inline-block'
    };
    // Template
    return (
      <div style={cssDiv}>
        <button type="button" onClick={handleRequest}>
          Request
        </button>
        <ul>
          {items.map(item => {
            return (
              <li key={item.num}>
                {item.num}
                &nbsp; - &nbsp;
                {item.name}
              </li>
            );
          })}
        </ul>
        <button type="button" onClick={handlePrevious}>
          &lt; prev
        </button>
        <button type="button" onClick={handleNext}>
          next &gt;
        </button>
      </div>
    );
  }
}

export default Pokemon;

Pokemon.propTypes = {
  items: PropTypes.arrayOf(PropTypes.shape({
    num: PropTypes.number.isRequired,
    name: PropTypes.string.isRequired,
    url: PropTypes.string.isRequired
  }).isRequired),
  handleNext: PropTypes.func,
  handlePrevious: PropTypes.func,
  handleRequest: PropTypes.func
};

Pokemon.defaultProps = {
  items: [
    {
      num: 0,
      name: 'initiate',
      url: ''
    }
  ],
  handleNext: () => {
    console.log('next');
  },
  handlePrevious: () => {
    console.log('prev');
  },
  handleRequest: () => {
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
  items: s.pokemonListSelector(state)
});

const mapDispatchToProps = dispatch => ({
  handleRequest: () => {
    dispatch(a.requestPokemon('first'));
  },
  handlePrevious: () => {
    dispatch(a.requestPokemon('prev'));
  },
  handleNext: () => {
    dispatch(a.requestPokemon('next'));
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

> in the browser you can see the previous elements
> click on the button "Pokemon" in the menu
> click on the button "Request", a list of pokemon will be displayed.
> click on button "< prev" or "next >" to request other pokemons.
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
      const data = action.payload.response.data.results.map(p => {
        // Extract pokemon id
        const id = p.url.match(/\/([0-9]*)\/$/)[1];
        // Simple pokemon object
        return {num: id, name: p.name, url: p.url};
      });
      // Erase previous list with new
      return {...state,
        items: data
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
export const pokemonSelector = state => state.pokemon.items;
~~~

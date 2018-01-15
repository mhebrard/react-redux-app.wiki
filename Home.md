# Create a Javascript / React / Redux App

## Before starting

* install [Git Bash](https://git-scm.com/)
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

* go to the project

~~~
cd react-redux-app
~~~

* open the project in your text editor

~~~
atom .
~~~

----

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

 * modif in `/src/index.js`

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

## Redux
Here we add a TODO list as describe in [redux basics](http://redux.js.org/docs/basics/)

### Store

* create Store

~~~
touch store.js
~~~

* code in `/src/store.js`

~~~
import {createStore} from 'redux';
import {syncHistoryWithStore} from 'react-router-redux';
import {browserHistory} from 'react-router';

const defaultState = {
  todos: [
    {id: 0, text: 'Define the store', completed: true}
  ],
  visibilityFilter: 'SHOW_ALL'
};

/* eslint-disable no-underscore-dangle */
const store = createStore(
  defaultState,
  window.__REDUX_DEVTOOLS_EXTENSION__ && window.__REDUX_DEVTOOLS_EXTENSION__()
);
/* eslint-enable */

export const history = syncHistoryWithStore(browserHistory, store);

export default store;
~~~

### Actions

* create action types and actions

~~~
mkdir actions
cd actions/
touch index.js types.js
~~~

* code in `/src/actions/types.js`

~~~
export const Todos = {
  ADD_TODO: 'ADD_TODO',
  TOGGLE_TODO: 'TOGGLE_TODO'
};

export const VisibilityFilter = {
  SET_VISIBILITY_FILTER: 'SET_VISIBILITY_FILTER'
};

export const Filters = {
  SHOW_ALL: 'SHOW_ALL',
  SHOW_COMPLETED: 'SHOW_COMPLETED',
  SHOW_ACTIVE: 'SHOW_ACTIVE'
};
~~~

* code in `/src/actions/index.js`

~~~
import {Todos, VisibilityFilter} from './types';

export function addTodo(text) {
  return {
    type: Todos.ADD_TODO,
    text
  };
}

export function setVisibilityFilter(filter) {
  return {
    type: VisibilityFilter.SET_VISIBILITY_FILTER,
    filter
  };
}

export function toggleTodo(id) {
  return {
    type: Todos.TOGGLE_TODO,
    id
  };
}
~~~

### Reducers

* create one reducer by state element

~~~
cd ../
mkdir reducers
cd reducers/
touch todos.js visibility-filter.js
~~~

* code in `/src/reducers/todos.js`

~~~
import {Todos} from '../actions/types';

function todos(state = [], action) {
  switch (action.type) {
    case Todos.ADD_TODO:
      return [
        ...state,
        {
          id: state.length,
          text: action.text,
          completed: false
        }
      ];
    case Todos.TOGGLE_TODO:
      return state.map(todo => {
        if (todo.id === action.id) {
          return Object.assign({},
            todo,
            {completed: !todo.completed}
          );
        }
        return todo;
      });
    default:
      return state;
  }
}

export default todos;
~~~

* code in `/src/reducers/visibility-filter.js`

~~~
import {VisibilityFilter, Filters} from '../actions/types';

function visibilityFilter(state = Filters.SHOW_ALL, action) {
  switch (action.type) {
    case VisibilityFilter.SET_VISIBILITY_FILTER:
      return action.filter;
    default:
      return state;
  }
}

export default visibilityFilter;
~~~

* combine reducers in a root reducer
* create a root reducer

~~~
touch index.js
~~~

* code in `/src/reducers/index.js`

~~~
import {combineReducers} from 'redux';
import {routerReducer} from 'react-router-redux';

import todos from './todos';
import visibilityFilter from './visibility-filter';

const rootReducer = combineReducers({
  todos,
  visibilityFilter,
  routing: routerReducer
});

export default rootReducer;
~~~

### Update Store

* modif id `/src/store.js`

~~~
import {Filters} from './actions/types';
import rootReducer from './reducers/index';
~~~
~~~
const defaultState = {
  todos: [
    {id: 0, text: 'Define the store', completed: true}
  ],
  visibilityFilter: Filters.SHOW_ALL
};
~~~
~~~
/* eslint-disable no-underscore-dangle */
const store = createStore(
  rootReducer, defaultState,
  window.__REDUX_DEVTOOLS_EXTENSION__ && window.__REDUX_DEVTOOLS_EXTENSION__()
);
/* eslint-enable */
~~~

### Provider

* Prepare Router to provide the store to react components
* modif in `/src/router.js`

~~~
import {Router, Route, IndexRoute} from 'react-router';
import {Provider} from 'react-redux';
import store, {history} from './store';
~~~
~~~
const defaultRouter = (
  <Provider store={store}>
    <Router history={history}>
      <Route path="/" component={App}>
        <IndexRoute component={Button}/>
        <Route path="/todoapp" component={TodoApp}/>
      </Route>
    </Router>
  </Provider>
);
~~~

> In the Browser you can go in the inspector, in the `Redux` tab, 
> and see some `@@router` actions dispatched when you change page.

## Todo App
TodoApp component is composed of 3 sub-components. The form to add a todo, the list of todo, and a menu to change the filters.

### Sub-components

* create components

~~~
cd ../components
touch add-todo.js todo-list.js footer.js
~~~

* code in `/src/components/add-todo.js`

~~~
import React from 'react';

const AddTodo = () => (
  <div>
    <form>
      <input
        type="text"
        />
      <button type="submit">
        Add todo
      </button>
    </form>
  </div>
);

export default AddTodo;
~~~

* code in `/src/components/todo-list.js`

~~~
import React from 'react';

const TodoList = () => (
  <div>
    This will be my TodoList
  </div>
);

export default TodoList;
~~~

* code in `/src/components/footer.js`

~~~
import React from 'react';

const Footer = () => (
  <div>
    Show:
    {' '}
    All
    {' - '}
    Active
    {' - '}
    Completed
  </div>
);

export default Footer;
~~~

* prepare TodoApp to display the sub components
* modif in `/src/components/todo-app.js`

~~~
import AddTodo from './add-todo';
import TodoList from './todo-list';
import Footer from './footer';
~~~
~~~
const TodoApp = () => (
  <div>
    <AddTodo/>
    <TodoList/>
    <Footer/>
  </div>
);
~~~

> In the Browser you can see the different components of TodoApp

### Display Todos

In `store.js` we define a `defaultState` with one todo as example. Let's display it.
TodoList component is composed of a list of Todo component.

* create Todo component

~~~
touch todo.js
~~~

* code in `/src/components/todo.js`

~~~
import React, {Component} from 'react';
import PropTypes from 'prop-types';

class Todo extends Component {
  // Bind the click handler to the component
  constructor() {
    super();
    this.handleClick = this.handleClick.bind(this);
  }
  render() {
    // The data of the todo to display
    const {todo} = this.props;
    return (
      <li
        style={{
          textDecoration: todo.completed ? 'line-through' : 'none',
          cursor: 'pointer'
        }}
        onClick={this.handleClick}
        >
        {todo.text}
      </li>
    );
  }
  // The action called on click
  handleClick() {
    this.props.todoOnClick(this.props.todo.id);
  }
}

// Description of the specific data needed by the component
Todo.propTypes = {
  todo: PropTypes.shape({
    id: PropTypes.number.isRequired,
    completed: PropTypes.bool.isRequired,
    text: PropTypes.string.isRequired
  }).isRequired,
  todoOnClick: PropTypes.func.isRequired
};

export default Todo;
~~~

* Todo component is instantiated by TodoList component
* modif in `/src/components/todo-list.js`

~~~
import PropTypes from 'prop-types';
import Todo from './todo';
~~~
~~~
// The todo list and the action to pass to each todo
const TodoList = ({todos, todoOnClick}) => (
  <div>
    <ul>
      {todos.map(todo => {
        return (
          <Todo
            key={todo.id}
            todo={todo}
            todoOnClick={todoOnClick}
            />
        );
      })}
    </ul>
  </div>
);
~~~
~~~
// Description of the data needed by the component
TodoList.propTypes = {
  todos: PropTypes.arrayOf(PropTypes.shape({
    id: PropTypes.number.isRequired,
    completed: PropTypes.bool.isRequired,
    text: PropTypes.string.isRequired
  }).isRequired).isRequired,
  todoOnClick: PropTypes.func.isRequired
};
~~~
~~~
// Default data if empty
TodoList.defaultProps = {
  todos: [{
    id: 0,
    completed: false,
    text: 'default todo'
  }],
  todoOnClick: () => {
    console.log('default');
  }
};
~~~

> In the Browser, you can see a list of one todo with the label `default todo`.
> Notice that is it the default value set inside the TodoList component.
> It is not the data from the Store (yet)

### Connect the store

Redux separate the **presentational components** render data, and the **containers components** that modify the data.
Basically the presentational components do not know about the state or the actions. The containers will get the state and feed the components with the data they need to render. 
In a Redux app, we need to **connect** the state with the component using a container.

* create TodoAppContainer component

~~~
cd ../
mkdir containers
cd containers
touch todo-app-container.js
~~~

* code in `/src/containers/todo-app-container.js`

~~~
import {connect} from 'react-redux';
import {toggleTodo} from '../actions/index';
import TodoApp from '../components/todo-app';

const mapStateToProps = state => ({
  todos: state.todos
});

const mapDispatchToProps = dispatch => ({
  todoOnClick: id => dispatch(toggleTodo(id))
});

const TodoAppContainer = connect(
  mapStateToProps,
  mapDispatchToProps
)(TodoApp);

export default TodoAppContainer;
~~~

* update Router to use TodoAppContainer
* modif in `/src/router.js`

~~~
import TodoAppContainer from './containers/todo-app-container';
~~~
~~~
const defaultRouter = (
  <Provider store={store}>
    <Router history={history}>
      <Route path="/" component={App}>
        <IndexRoute component={Button}/>
        <Route path="/todoapp" component={TodoAppContainer}/>
      </Route>
    </Router>
  </Provider>
);
~~~

* Update TodoApp to pass props to its children
* modif in `/src/components/todo-app.js`

~~~
import React, {Component} from 'react';
~~~
~~~
class TodoApp extends Component {
  render() {
    return (
      <div>
        <AddTodo {...this.props}/>
        <TodoList {...this.props}/>
        <Footer {...this.props}/>
      </div>
    );
  }
}
~~~

> In the Browser, you can see the todo labelled `Define the store` that come from the store.
> You can toggle it back and forth.

### Add Todo

For adding a todo to the list we need to dispatch the action addTodo on submit the form.
AddTodo should stay a presentational component. Then we need to give him the action addTodo using a container.
We could create a AddTodoContainer, but we can also use the TodoAppContainer we already have to pass the actions to its children.

* modif in `/src/components/add-todo.js`

~~~
import PropTypes from 'prop-types';
~~~
~~~
const AddTodo = ({addOnSubmit}) => (
  <div>
    <form onSubmit={addOnSubmit}>
      <input
        type="text"
        />
      <button type="submit">
        Add todo
      </button>
    </form>
  </div>
);
~~~
~~~
AddTodo.propTypes = {
  addOnSubmit: PropTypes.func.isRequired
};
~~~

* update TodoAppContainer to pass addOnSubmit
* modif in `/src/containers/todo-app-containers.js`

~~~
import {addTodo, toggleTodo} from '../actions/index';
~~~
~~~
const mapDispatchToProps = dispatch => ({
  addOnSubmit: e => {
    e.preventDefault();
    const input = e.target.querySelector('input');
    dispatch(addTodo(input.value));
    input.value = '';
  },
  todoOnClick: id => dispatch(toggleTodo(id))
});
~~~

> In the Browser, you can add a todo to the list using the form.

### Filters
The Footer component will display the visibility filters. We need a button for each filter that will update the store according the user click.
Each button and on click event will be manage by one component.

* create Filter component

~~~
cd ../components/
touch filter.js
~~~

* code in `/src/components/filter.js`

~~~
import React, {Component} from 'react';
import PropTypes from 'prop-types';

class Filter extends Component {
  constructor() {
    super();
    this.handleClick = this.handleClick.bind(this);
  }
  render() {
    const {label, filter, visibilityFilter} = this.props;
    return (
      <span
        style={{
          textDecoration: filter === visibilityFilter ? 'underline' : 'none',
          cursor: 'pointer'
        }}
        onClick={this.handleClick}
        >
        {label}
      </span>
    );
  }
  handleClick() {
    this.props.filterOnClick(this.props.filter);
  }
}

Filter.propTypes = {
  label: PropTypes.string.isRequired,
  filter: PropTypes.string.isRequired,
  visibilityFilter: PropTypes.string.isRequired,
  filterOnClick: PropTypes.func.isRequired
};

export default Filter;
~~~

* update Footer component to use Filter
* modif in `/src/components/footer.js`

~~~
import React, {Component} from 'react';
import PropTypes from 'prop-types';
import Filter from './filter';
~~~
~~~
class Footer extends Component {
  render() {
    const {filters} = this.props;
    return (
      <div>
        Show:
        {' '}
        <Filter
          label="All"
          filter={filters.SHOW_ALL}
          {...this.props}
          />
        {' - '}
        <Filter
          label="Active"
          filter={filters.SHOW_ACTIVE}
          {...this.props}
          />
        {' - '}
        <Filter
          label="Completed"
          filter={filters.SHOW_COMPLETED}
          {...this.props}
          />
      </div>
    );
  }
}
~~~
~~~
Footer.propTypes = {
  filters: PropTypes.object.isRequired
};
~~~

* update TodoAppContainer to pass the props needed by Footer and Filter and to manage visibilityFilter
* modif in `/src/containers/todo-app-container.js`

~~~
import {addTodo, setVisibilityFilter, toggleTodo} from '../actions/index';
import {Filters} from '../actions/types';
~~~
~~~
// Filters
const getVisibleTodos = (todos, filter) => {
  switch (filter) {
    case Filters.SHOW_ALL:
      return todos;
    case Filters.SHOW_COMPLETED:
      return todos.filter(t => t.completed);
    case Filters.SHOW_ACTIVE:
      return todos.filter(t => !t.completed);
    default:
      throw new Error('Unknown Filter: ' + filter);
  }
};
~~~
~~~
const mapStateToProps = state => ({
  filters: Filters,
  todos: getVisibleTodos(state.todos, state.visibilityFilter),
  visibilityFilter: state.visibilityFilter
});
~~~
~~~
const mapDispatchToProps = dispatch => ({
  addOnSubmit: e => {
    e.preventDefault();
    const input = e.target.querySelector('input');
    dispatch(addTodo(input.value));
    input.value = '';
  },
  filterOnClick: f => dispatch(setVisibilityFilter(f)),
  todoOnClick: id => dispatch(toggleTodo(id))
});
~~~

> In the Browser, you can click on the different filters and it display only the corresponding todo

## API call
When we need to call an API, we need to deal with asynchronous data flow.
Redux use **Middleware** for handle that. Middleware consume actions and re-dispatch actions to the reducers. 
We also need specific actions to handle the request status.
Let's call a initial todo list asynchronously in our app.

* create data file

~~~
cd ../../public/
touch todos.json
~~~

* code in `/public/todos.json`

~~~
{ "todos": [
  {"id": 0, "text": "Run App", "completed": true},
  {"id": 1, "text": "Routing", "completed": true},
  {"id": 2, "text": "Redux Store", "completed": true},
  {"id": 3, "text": "Dispatch Actions", "completed": true},
  {"id": 4, "text": "Todo List", "completed": true},
  {"id": 5, "text": "API Call", "completed": false}
]}
~~~

* create request action types
* modif in `/src/actions/types.js`

~~~
export const Request = {
  GET_TODO: 'GET_TODO',
  GET_TODO_ERROR: 'GET_TODO_ERROR',
  GET_TODO_RESPONSE: 'GET_TODO_RESPONSE'
};
~~~

* create DataService middleware

~~~
cd ../src/
mkdir middlewares
cd middlewares/
touch data-service.js
~~~

* code in `/src/middlewares/data-service.js`

~~~
import request from 'superagent';
import {Request} from '../actions/types';

// Generic request
const getApi = next => (route, name, key) => {
  request
  .get(route)
  .end((err, res) => {
    let out = '';
    if (err) {
      out = next({
        type: Request[`${name}_ERROR`],
        err
      });
    } else {
      const data = JSON.parse(res.text);
      out = next({
        type: Request[`${name}_RESPONSE`],
        data: data[key]
      });
    }
    return out;
  });
};

// Action consumer
const dataService = store => next => action => {
  next(action);
  const api = getApi(next);
  switch (action.type) {
    case Request.GET_TODO:
      api('/todos.json', Request.GET_TODO, 'todos');
      break;
    default:
      break;
  }
};

export default dataService;
~~~

* Add the middleware to the store and a loading state
* modif in `/src/store.js`

~~~
import {createStore, applyMiddleware, compose} from 'redux';
import dataService from './middlewares/data-service';
~~~
~~~
const defaultState = {
  loading: false,
  todos: [
    {id: 0, text: 'Define the store', completed: true}
  ],
  visibilityFilter: Filters.SHOW_ALL
};
~~~
~~~
/* eslint-disable no-underscore-dangle */
const composeEnhancers = window.__REDUX_DEVTOOLS_EXTENSION_COMPOSE__ || compose;
const store = createStore(
  rootReducer, defaultState, composeEnhancers(
    applyMiddleware(dataService)
  ));
/* eslint-enable */
~~~

* update todo reducer to manage the request
* modif in `/src/reducers/todos.js`

~~~
import {Todos, Request} from '../actions/types';
~~~
~~~
    case Request.GET_TODO_RESPONSE:
      return action.data;
~~~

* create a reducer for loading state

~~~
cd ../reducers/
touch loading.js
~~~

* code in `/src/reducers/loading.js`

~~~
import {Request} from '../actions/types';

const loading = (state = false, action) => {
  switch (action.type) {
    case Request.GET_TODO:
      return true;
    case Request.GET_TODO_RESPONSE:
      return false;
    case Request.GET_TODO_ERROR:
      return false;
    default:
      return state;
  }
};

export default loading;
~~~

* update root reducer to include loading reducer
* modif in `/src/reducers/index.js`

~~~
import loading from './loading';
~~~
~~~
const rootReducer = combineReducers({
  loading,
  todos,
  visibilityFilter,
  routing: routerReducer
});
~~~

* update TodoList component to display loading state
* modif in `/src/components/todo-list.js`

~~~
const TodoList = ({todos, todoOnClick, loading}) => (
  <div>
    {loading ? <h3>loading...</h3> : ''}
    <ul>
      {todos.map(todo => {
        return (
          <Todo
            key={todo.id}
            todo={todo}
            todoOnClick={todoOnClick}
            />
        );
      })}
    </ul>
  </div>
);
~~~
~~~
TodoList.propTypes = {
  todos: PropTypes.arrayOf(PropTypes.shape({
    id: PropTypes.number.isRequired,
    completed: PropTypes.bool.isRequired,
    text: PropTypes.string.isRequired
  }).isRequired).isRequired,
  todoOnClick: PropTypes.func.isRequired,
  loading: PropTypes.bool.isRequired
};
~~~
~~~
TodoList.defaultProps = {
  todos: [{
    id: 0,
    completed: false,
    text: 'default todo'
  }],
  todoOnClick: () => {
    console.log('todoOnClick');
  },
  loading: false
};
~~~

* update TodoAppContainer to pass loading state
* modif in `/src/container/todo-app-container.js`

~~~
const mapStateToProps = state => ({
  filters: Filters,
  loading: state.loading,
  todos: getVisibleTodos(state.todos, state.visibilityFilter),
  visibilityFilter: state.visibilityFilter
});
~~~

* update Index to dispatch GET_TODO onload
* modif in `/src/index.js`

~~~
import store from './store';
import {Request} from './actions/types';
~~~
~~~
store.dispatch({type: Request.GET_TODO});
~~~

> In the browser, you now see the list of todos loaded from `todos.js`.
> If you go in the inspector, under Redux tab, You can jump on GET_TODO action
> and then the the 'pending' state with `loading...` text instead of the list

**THE END**
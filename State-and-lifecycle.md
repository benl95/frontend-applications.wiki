## State

React components has a built-in state object. The state object is where you store property values that belongs to the component. When the state object changes, the component re-renders.

In a class component state is initialized by creating a class constructor: 

```js

constructor(props) {
  super(props)
  this.state = { lat: null }
}

```

To re-render a component and update the state the method `setState` must be used. `setState()` enqueues changes to the component state and tells React that this component and its children need to be re-rendered with the updated state. This is the primary method you use to update the user interface in response to event handlers and server responses.

In the following example state is initialized and set to null. When the latitude of the user is retrieved the state will be updated using `setState()`:

```js

class App extends React.Component {
	state = { latt: null, errorMessage: '' };

	componentDidMount() {
		window.navigator.geolocation.getCurrentPosition(
			(position) => this.setState({ lat: position.coords.latitude }),
			(err) => this.setState({ errorMessage: err.message })
		);
	}

``` 

## Lifecycle methods

Each component in React has a lifecycle which you can monitor and manipulate during its three main phases. The three phases are: Mounting, Updating, and Unmounting. A visual cheatsheet that can be used is the following from the React docs: [Lifecycle cheatsheet](https://projects.wojtekmaj.pl/react-lifecycle-methods-diagram/)

### Mounting
These methods are called in the following order when an instance of a component is being created and inserted into the DOM:

constructor()
static getDerivedStateFromProps()
render()
componentDidMount()

### Updating
An update can be caused by changes to props or state. These methods are called in the following order when a component is being re-rendered:

static getDerivedStateFromProps()
shouldComponentUpdate()
render()
getSnapshotBeforeUpdate()
componentDidUpdate()

For my component I used the following lifecycle methods:

* constructor()
* render()
* componentDidUpdate()
* componentDidMount()



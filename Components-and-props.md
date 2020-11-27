Components lets us split the UI into different reusable pieces and think about each piece in isolation. Conceptually, components are like JavaScript functions. They accept arbitrary inputs (called “props”) and return React elements describing what should appear on the screen.

Components can be defined in React in two ways: a function component and a class component.

Function component:

```js
function Welcome(props) {
  return <h1>Hello, {props.name}</h1>;
}
```

Class component:

```js
class Welcome extends React.Component {
  render() {
    return <h1>Hello, {this.props.name}</h1>;
  }
}
```

The only method you must define in a component subclass is the `render()` method. All other methods are optional. 

Components can be rendered by passing it to:

```js
ReactDOM.render(<Welcome />, document.getElementById('root'))
```

# Extracting and composing components

Components can also be split into smaller components and be composed together again. See the following example where I created two components to eventually create one table component: 

```js

const TableHeader = () => {
	return (
		<thead>
			<tr>
				<th>Name</th>
				<th>Job</th>
			</tr>
		</thead>
	);
};

const TableBody = (props) => {
	const rows = props.characterData.map((row, index) => {
		return (
			<tr key={index}>
				<td>{row.name}</td>
				<td>{row.job}</td>
				<td onClick={() => props.removeCharacter(index)}>Delete</td>
			</tr>
		);
	});
	return <tbody>{rows}</tbody>;
};

const Table = (props) => {
	const { characterData, removeCharacter } = props;

	return (
		<table>
			<TableHeader />
			<TableBody characterData={characterData} removeCharacter={removeCharacter} />
		</table>
	);
};

export default Table;

```

## Props

React Props are arguments passed into React components. Props are passed to components via HTML attributes. n a nutshell, props are used to pass data from a parent component to a child component in React and they are the main mechanism for component communication. 

See the following example where props are used:

```js

function Welcome(props) {
  return <h1>Hello, {props.name}</h1>;
}

function App() {
  return (
    <div>
      <Welcome name="Sara" />
      <Welcome name="Cahal" />
      <Welcome name="Edite" />
    </div>
  );
}

```

Sources: 

* [Components and Props](https://reactjs.org/docs/components-and-props.html)
* [React.component](https://reactjs.org/docs/react-component.html)


 



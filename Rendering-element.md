Unlike browser DOM objects, React elements are plain objects. React DOM takes care of updating the DOM to match the React elements.

## Rendering an Element into DOM

Applications just built with React usually have a single root DOM node. To render a React element into a root DOM node pass both to `ReactDOM.render()`.

An example in my application is rendering the App component by passing it to ReactDOM as following:


```js
import ReactDOM from 'react-dom';

ReactDOM.render(<App />, document.querySelector('#root'));
```

## Updating the rendered elements

React elements are immutable. Once you've created an element you can't change its children or attributes. To update a UI create a new element and pass it to `ReactDOM.render()`. In the following example the `tick` component it calls `ReactDOM.render()` from a `setInterval()` callback. 

```js

function tick() {
  const element = (
    <div>
      <h1>Hello, world!</h1>
      <h2>It is {new Date().toLocaleTimeString()}.</h2>
    </div>
  );
  ReactDOM.render(element, document.getElementById('root'));
}

setInterval(tick, 1000);

```
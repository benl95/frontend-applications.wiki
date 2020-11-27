To start off learning React I went to the documentation of React and saw that they recommended a tutorial to get an overview of what react does and what the fundamentals are. The tutorial can be found on [React Tutorial: An Overview and Walkthrough](https://www.taniarascia.com/getting-started-with-react/).

To create a React app you first go to the terminal and browse to the desired directory:

`cd desktop`

To create the React app run the following command:

`npx create-react-app <projectname>`

The application comes with a standard boilerplate that is created by Facebook. React is designed around the concept of reusable components. You define small components and you put them together to form bigger components. A React component — in its simplest form — is a plain-old JavaScript function. 

To create a Class component you start of with the following syntax:

```js
Class component HelloWorld extends React.Component {
   render() {
      return <h1>Hello World!</h1>
 }
}

```

Next you import the component in App.js and render it to view:

```js

import React from 'react';
import ReactDOM from 'react-dom';
import HelloWorld from './HelloWorld';

class App extends React.Component {
   render() {
     <HelloWorld /> 
 }
}

ReactDOM.render(<App />, document.getElementById('root'));

```



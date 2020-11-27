The course started off with and introduction and explanation about JSX. 

Rendering of elements is mainly done via JSX. This is a syntax extension to Javascript. It is also possible to do create and render components with Javascript but the React docs recommend to use JSX. 

In the following code I created a App component and used JSX to render it to view. JSX makes it possible to use expressions inside JSX elements. 

I did this by storing `'Enter name'` in the variable labelText and eventually render it in an element using the curly braces invoke the variable as following: `{labelText}`. Inside the curly braces we can put any valid Javascript expression. 

It is also possible to define the style of an element by giving it attributes. To style an element the code is wrapped in curly braces and unlike CSS you don't use a hyphen to separate words, instead pascalCase is used. Via JSX this is done by `style={{backgroundColor: 'blue', color: 'white'}}`.

```js

// Import the React and ReactDOM libraries
import React from 'react';
import ReactDOM from 'react-dom';

// Create a React component
const App = () => {
	const buttonText = { text: 'Click me' };
	const labelText = 'Enter name:';

	return (
		<div>
			<label className="label" htmlFor="name">
				{labelText}
			</label>
			<input id="name" type="text" />
			<button style={{ backgroundColor: 'blue', color: 'white' }}>{buttonText.text}</button>
		</div>
	);
};

// Take the React component and show it on the screen
ReactDOM.render(<App />, document.querySelector('#root'));

```

The result is the following: 

<img width="318" alt="Schermafbeelding 2020-11-27 om 11 25 28" src="https://user-images.githubusercontent.com/43675725/100439071-52affd80-30a3-11eb-9eeb-67c352bb08b6.png">

Source: [Modern React with Redux](https://www.udemy.com/course/react-redux/)
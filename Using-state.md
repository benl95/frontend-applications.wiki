The last thing I did in the course was using state to render data based on certain conditions.

First I created the component `SeasonDisplay` and wrote a function `getSeason` to determine what season it is depending on the hemisphere you are living in. The getSeason function is invoked in the variable season. Latitude is provided via props and month is determined by creating a new date object using the `getMonth()` method to determine the month. The content shown to the user depending on the state is stored in the variable `seasonConfig`. 

```js

const seasonConfig = {
	summer: {
		text: 'Lets hit the beach',
		iconName: 'sun',
	},
	winter: {
		text: 'Burr, it is chilly',
		iconName: 'snowflake',
	},
};

const getSeason = (lat, month) => {
	if (month > 2 && month < 9) {
		return lat > 0 ? 'summer' : 'winter';
	} else {
		return lat > 0 ? 'winter' : 'summer';
	}
};

const SeasonDisplay = (props) => {
	const season = getSeason(props.lat, new Date().getMonth());
	const { text, iconName } = seasonConfig[season]; // { text, iconName }

	return (
		<div className={`season-display ${season}`}>
			<i className={`icon-left massive ${iconName} icon`} />
			<h1>{text}</h1>
			<i className={`icon-right massive ${iconName} icon`} />
		</div>
	);
};

```

In index.js I created a App component and initialized the state using `state = { latt: null, errorMessage: '' }`. componentDidMount() is invoked immediately when the App component is mounted to determine the the current position of the user. To determine the location of the user I use geolocation.getCurrentPosition API. When the latitude of the user is determined the state will be updated to the current latitude of the user by using `this.setState`.

To render data dynamically I created a `renderContent()` function that shows content from the `seasonConfig` object depending on the hemisphere the user is living in. `renderContent()` is invoked when rendering to determine the content to be displayed.  

```js

class App extends React.Component {
	state = { latt: null, errorMessage: '' };

	componentDidMount() {
		window.navigator.geolocation.getCurrentPosition(
			(position) => this.setState({ lat: position.coords.latitude }),
			(err) => this.setState({ errorMessage: err.message })
		);
	}

	renderContent() {
		if (this.state.errorMessage && !this.state.lat) {
			return <div>Error: {this.state.errorMessage}</div>;
		}

		if (!this.state.errorMessage && this.state.lat) {
			return <SeasonDisplay lat={this.state.lat} />;
		}

		return <Spinner message="Please accept location request" />;
	}

	render() {
		return <div className="border red">{this.renderContent()}</div>;
	}
}

```

The result is the following:

Northern hemisphere content:

<img width="289" alt="Schermafbeelding 2020-11-27 om 11 52 52" src="https://user-images.githubusercontent.com/43675725/100441916-7d03ba00-30a7-11eb-9abc-17313a43b82c.png">

Southern hemisphere content:

<img width="292" alt="Schermafbeelding 2020-11-27 om 11 54 26" src="https://user-images.githubusercontent.com/43675725/100441936-87be4f00-30a7-11eb-8b98-fed9ca14a52a.png">


After this I decided to put the course on hold because I was feeling like the coming subjects in the course would be to advanced for me to understand. To get a better understanding and create a fundament I decided to continue with reading the official docs of the React framework. The reason I also did this course was because the documentation could be a little abstract at times and I wanted to see for myself what is possible with React, hence I chose to do part of the course. 

Source: [Modern React with Redux](https://www.udemy.com/course/react-redux/)
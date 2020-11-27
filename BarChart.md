The coolest component I made would be the BarChart.js component. 

The state of the bar chart is initialized and set state to 'main' to load in data dynamically

```js

constructor(props) {
	super(props);
	this.mainBarChart = this.mainBarChart.bind(this);
	this.state = { currentData: 'main' };
	this.ref = React.createRef();
} 

```

I'm rendering the D3 graph and using React's lifecycle method `componentDidMount() & componentDidUpdate()` to render and update the bar chart. 

```js

	componentDidMount() {
		this.mainBarChart();
	}

	componentDidUpdate() {
		this.mainBarChart();
	}

```

The data is passed as a props so that the data can be rendered dynamically making the component reusable for other datasets. To make it possible to load in data dynamically I use the ternary operator to determine which dataset is to be shown. If 'main' is `true` mainData will be shown else minorData will be shown. 

```js

mainBarChart() {
		const svg = select(this.ref.current);
		const data =
			this.state.currentData === 'main'
				? this.props.MainData
				: this.props.MinorData;
		const width = this.props.width;
		const height = this.props.height;
		const xValue = (data) => data[this.props.xAxis];
		const yValue = (data) => data[this.props.yAxis];

```

To change the state of the bar chart I used the setState method when the button is clicked to change the props that are being passed to the bar chart. 

```js

<button onClick={() => this.setState({ currentData: 'main' })}>
<button onClick={() => this.setState({ currentData: 'minor' })}>

```

In the App component the datasets will be imported and passed as props to MainData and MinorData:

```js 

import MainFuel from '../store/mainFuelData';
import MinorFuel from '../store/minorFuelData';
import Co2Emission from '../store/co2Emission';
import EmissionCode from '../store/emissionCode';

<BarChart
	width={660}
	height={300}
	text="Verdeling van de gebruikte brandstof types in Nederland van 1000.00 auto's"
	FirstButton="Main Fuels"
	SecondButton="Miscellaneous Fuels"
	MainData={MainFuel}
	MinorData={MinorFuel}
	xAxis="amount"
	yAxis="fuel"
/>

<BarChart
	width={660}
	height={300}
	text="Verdeling emissie codes en CO2 uitstoot van 1000.00 auto's"
	FirstButton="Emission codes"
	SecondButton="CO2 Emission"
	MainData={EmissionCode}
	MinorData={Co2Emission}
	xAxis="amount"
	yAxis="group"
/>

```


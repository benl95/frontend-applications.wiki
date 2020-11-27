The following thing I did in the course is create a more complex component by also using props. First I created the components: `CommentDetail and ApprovalCard`. 

In the CommentDetail component props are provided by providing the props argument in a function component. To make the component render data dynamically the following props are provided: `props.avatar, props.author, props.timeAgo, props.text`

```js

const CommentDetail = (props) => {
	return (
		<div className="comment">
			<a href="/" className="avatar">
				<img alt="avatar" src={props.avatar} />
			</a>
			<div className="content">
				<a href="/" className="author">
					{props.author}
				</a>
				<div className="metadata">
					<span className="date">{props.timeAgo}</span>
				</div>
				<div className="text">{props.text}</div>
			</div>
		</div>
	);
};

```

Next I created the ApprovalCard component. In content I pass the `props.children` to render the children elements. Inside the `"content" div` I nest the component `CommentDetail`. 

```js

const ApprovalCard = (props) => {
	return (
		<div className="ui card">
			<div className="content">{props.children}</div>
			<div className="extra content">
				<div className="ui two buttons">
					<div className="ui basic green button">Approve</div>
					<div className="ui basic red button">Reject</div>
				</div>
			</div>
		</div>
	);
};

```

The result is the following:

<img width="291" alt="Schermafbeelding 2020-11-27 om 11 21 42" src="https://user-images.githubusercontent.com/43675725/100438679-cd2c4d80-30a2-11eb-9364-2b293d58eb46.png">

Source: [Modern React with Redux](https://www.udemy.com/course/react-redux/)
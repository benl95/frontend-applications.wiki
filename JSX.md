JSX is a syntax extension to Javascript. JSX produces 'React' elements. 

In the following example the variable `name` is declared and rendered to view by wrapping the variable in curly braces as following `{name}`.

```js

const name = 'Josh Perez';
const element = <h1>Hello, {name}</h1>;

ReactDOM.render(
  element,
  document.getElementById('root')
);

```

## Expressions

Any valid Javascript expression can be put into JSX. For example `2 + 2, user.firstName`.

After compilation JSX becomes Javascript expressions to, this means it also possible to use JSX `if/else` statements as following:

```js

function getGreeting(user) {
  if (user) {
    return <h1>Hello, {formatName(user)}!</h1>;
  }
  return <h1>Hello, Stranger.</h1>;
}

```

## Attributes

It is also possible to specify attributes to JSX elements. For example the style of an element can be specified in the attribute as following:

```js

  <svg
    ref={this.ref}
    width={660}
    height={330}
    style={{ overflow: 'visible' }}
  />

```

## Children

If an element is empty in JSX you may close the element immediately using `/>`.

JSX element may also contain children:

```js

const element = (
  <div>
    <h1>Hello!</h1>
    <h2>Good to see you here.</h2>
  </div>
);

```

Source: [Introducing JSX](https://reactjs.org/docs/introducing-jsx.html)


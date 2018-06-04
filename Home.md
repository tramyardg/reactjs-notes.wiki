## Table of Contents
- [create ReactJS app](#create-reactjs-app)
- [two important imports](#two-important-imports)
- [self closing tag](#self-closing-tag)
- [curly braces in JSX](#curly-braces-in-jsx)
- [comments](#comments)
- [styles in JSX](#styles-in-jsx)
- [conditional statement in JSX](#conditional-statement-in-jsx)
- [createElement](#createelement)
- [handle event](#handle-event)
- [class name](#class-name)
- [render a component](#render-a-component)
- [importing a component](#importing-a-component)
***
### create ReactJS app
```
npx create-react-app myapp
cd myapp
npm start
```
### two important imports
```
import React from 'react'; {// for creating component}
import ReactDOM from 'react-dom'; {// for rendering}
```
### self closing tag
```
In JSX, you have to include the slash.
Fine in JSX: <br />
NOT FINE AT ALL in JSX: <br>
```
### curly braces in JSX
```
Even though I am located in between JSX tags, treat me like ordinary JavaScript and not like JSX.
You can do this by wrapping your code in curly braces.
<h1>{2 + 3}</h1>
```
### comments
- {// This is a comment }
- {/* This is a comment */}
- /* 
Multi
Line
Comment
*/
### styles in JSX
```
We can represent this as a JavaScript object in the CamelCase fashion.
var headingStyle = { backgroundColor: 'FloralWhite', fontSize: '19px'};
return (
  <th style={headingStyle}>heading</th>
);
```
### conditional statement in JSX
```
// Moving if/else logic to a function
var showResult = function() {
  if(this.props.success === true)
    return <SuccessComponent />
  else
    return <ErrorComponent />
};
// Using ternary operator
<div className={ success ? 'green' : 'red' }/>
React.createElement("div", {className: success ? 'green' : 'red'});
---
if (coinToss() === 'heads') {
    img = <img src={pics.kitty} />
} else {
    img = <img src={pics.doggy} />
}
const img = <img src={pics[coinToss() == 'heads' ? 'kitty' : 'doggy']} />;
```
### createElement
React.createElement(type, [props], [...children])
- type: (such as 'div' or 'span'
- [props]:  React component type (a class or a function), or a React fragment type.
- [...children]
```
// Using HTML entity inside JSX tags.
<div> Mike &amp; Shawn </div>
// will produce
React.createElement("div", null, " Mike & Shawn ")
```
### handle event
```
class Button extends React.Component {
  scream() {
    alert('AAAAAAAAHHH!!!!!');
  }
  render() {
    return <button onClick={this.scream}>AAAAAH!</button>;
  }
}
```
### class name
Class name should be written in UpperCamelCase.
```
class MyComponentClass extends Component {}
```
### render a component
```
ReactDOM.render(<MyComponentClass />, document.getElementById('app'));
```
### importing a component
```
import React from 'react';
export class Greeting extends React.Component {
  render() {
    return <h1>Hi there, {this.props.name}!</h1>;
  }
}
import React from 'react';
import ReactDOM from 'react-dom';
import { Greeting } from './Greeting';
class App extends React.Component {
  render() {
    return (
      <div>
        <h1>Hullo and, "Welcome to The Newzz," "On Line!"</h1>
        {<Greeting name="Leo" />}
        <article>Latest newzz:  where is my phone?</article>
      </div>
    );
  }
}
ReactDOM.render(<App />, document.getElementById('app'));
```
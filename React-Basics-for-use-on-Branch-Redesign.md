## React Basics
for codefordenver branch redesign

### Resources

[Thinking in React](https:  //facebook.github.io/react/docs/thinking-in-react.html)

[HTML to JSX compiler](https://facebook.github.io/react/html-jsx.html)

Poke around on it this week. If you have questions, let Willy know. Build some components. When it's usable, open up a PR and say "DO NOT MERGE" so it can autodeploy

Stylesheet - simplest for our purposes is to do a central Stylesheet

separate stuff into components
### To do static content:

##### add a new page

```
ReactDOM.render((
  ...
    ...
      <Route path="test" component={Test}/>```


##### defining what "test" component is

  simplest is to define a function - the function is a component

  return your component

  ```
render: function() {
    return (
      <div>
        <h1>hi</h1>
      </div>
      );
    }
    ```
//think I'm missing something here...

behind the scenes running Webpack and Babel

`const`
 is like `var`

`function ... (props)`
props are attributes

`<h1>Hi {props.name}</h1>`
passing in an attribute that passes in an object

---
using Webpack to combine in ES6 module syntax

`import React from 'react';`

do relative paths

`import test from './components/Test'`

`export default Test`

allows you to import it directly

"Destructuring" - [MDN's docs on this](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Destructuring_assignment)

pulling a key off an object

`const obj = {hi: 'there'};`

destructuring in the function argument equivalent of defining intermediary object;
can do it with multiples

can execute arbitrary javascript by enclosing it in brackets
`<h1>Hi {name + ' ' + lastname}</h1>`


### MarkdownRenderer.js
takes prop of markdown file
output will end up being html
makes it easy to update the content

## What is React?
React is a front-end JavaScript library.
React is a tool for building UI components.

### How does React Work?
React creates a VIRTUAL DOM in memory.
**Instead of manipulating the browser's DOM directly, React creates a virtual DOM in memory, where it does all the necessary manipulating, before making the changes in the browser DOM.**
**React only changes what needs to be changed!**
React finds out what changes have been made, and changes only what needs to be changed.



[react_intro](https://www.w3schools.com/react/react_intro.asp)

#### React Short 
If you install ES7+ React/Redux/React-Native snippets in VS Code, just type:

**rafce **→ creates an arrow function component with export
=> r: react a: arrow f: function c: component  e : export
Other Useful Snippets

**rafc → React Arrow Function Component (no export default)**

**rfc → React Functional Component**

**rcc → React Class Component**

**rce → React Class Export Component**

### React Life cycle
React Component Life Cycle Phases

A React component mainly goes through three phases:

* **Mounting**
Mounting means putting elements into the DOM. like constructor (),getDerivedStateFromProps(),  render()
* **Updating **
The next phase in the lifecycle is when a component is updated. getDerivedStateFromProps(), render()

* **Unmounting **
The next phase in the lifecycle is when a component is removed from the DOM, or unmounting as React likes to call it.

React has only one built-in method that gets called when a component is unmounted:componentWillUnmount()

[react_lifecycle](https://www.w3schools.com/react/react_lifecycle.asp)

## 🔹 What are React Hooks?

Hooks are functions that let you use React features (like state, lifecycle methods, etc.) inside functional components.

### Commonly Used Hooks

useState → To manage state (variables that change over time).

useEffect → To handle side effects (API calls, subscriptions, updating DOM).

useContext → To use context values without Consumer.

useRef → To access/manipulate DOM elements directly.

useReducer → For complex state logic (like Redux but inside component).

[React Hooks Code Example ](https://github.com/Pandey24/Interview/wiki/ReactCode)

### 🔹 What is useMemo?

useMemo is a React Hook that lets you memoize (cache) a computed value so that it doesn’t get recalculated on every render unless its dependencies change.

syntex
```
const memoizedValue = useMemo(() => {
  // expensive calculation
  return result;
}, [dependencies]);

```
When to Use useMemo

* Expensive calculations (loops, heavy math, filtering big arrays).

* Preventing unnecessary re-renders when passing objects/arrays as props.

* Avoiding recalculating derived data unless dependencies change.

### What is ES6?
ES6 stands for ECMAScript 6.

ECMAScript was created to standardize JavaScript, and ES6 is the 6th version of ECMAScript

* which version of JS is used in react : 
React itself doesn’t use a special version of JavaScript. Instead:
React apps are written using modern JavaScript (ES6 and beyond). Tools like Babel + Webpack/Vite make sure that code runs in all browsers, even those that don’t fully support ES6+.

Common ES6+ Features Used in React

* Classes → for class components (class MyComponent extends React.Component {})

* Arrow Functions → for event handlers and concise syntax

* Destructuring → const { name } = props;

* Template Literals → `Hello ${name}`

* Modules → import React from "react"; export default MyComponent;

* Spread/Rest Operator → { ...props }

* Async/Await & Promises → for API calls

* Optional Chaining & Nullish Coalescing (ES2020+) → user?.name ?? "Guest"

### What is JSX?
JSX stands for JavaScript XML.
JSX allows us to write HTML in React.
JSX makes it easier to write and add HTML in React.

### Virtual DOM

🔑 DOM vs Virtual DOM

1. DOM (Document Object Model)

The real structure of the HTML page in the browser.
Expensive to update frequently (slow for large apps).
Every change → browser re-paints & reflows the UI.

```
document.getElementById("btn").innerText = "Clicked!";
```

Virtual DOM = a lightweight copy of the Real DOM in memory.

It’s just a JavaScript object that represents the UI.
When state/props change, React creates a new Virtual DOM tree.

React compares it with the previous Virtual DOM using a process called diffing.

It finds only the parts that changed (not the whole tree).

React updates only those specific elements in the real DOM (via reconciliation).

### Main Types of Components in React
1. Functional Components (Modern Standard ✅)

JavaScript functions that return JSX.

Can use React Hooks (useState, useEffect, etc.).

Lightweight and easier to test.
```
function Welcome(props) {
  return <h1>Hello, {props.name}</h1>;
}

/// using arrow function
const Welcome = ({ name }) => <h1>Hello, {name}</h1>;

```
2. Class Components (Older Way)

ES6 classes that extend React.Component.

Can use lifecycle methods (componentDidMount, componentDidUpdate, etc.).

Still supported, but mostly replaced by functional components + hooks.
```
class Welcome extends React.Component {
  render() {
    return <h1>Hello, {this.props.name}</h1>;
  }
}
```
3. Presentational (Stateless) vs Container (Stateful)

Presentational Component: Focuses only on UI. Receives data via props, doesn’t manage state.

Container Component: Manages state and logic; passes data down to child components.
```
// Presentational
const User = ({ name }) => <p>{name}</p>;

// Container
function UserList() {
  const [users] = React.useState(["Alice", "Bob"]);
  return users.map(u => <User key={u} name={u} />);
}
```
4. Controlled vs Uncontrolled Components

Controlled: Form input values are controlled by React state.

Uncontrolled: Form inputs manage their own state (accessed via ref).

```
// Controlled
<input value={name} onChange={(e) => setName(e.target.value)} />

// Uncontrolled
<input type="text" ref={inputRef} />

```

5. Pure Components

Special class component (React.PureComponent) that automatically implements shallow comparison of props & state to prevent unnecessary re-renders.

In functional components, we use React.memo for the same purpose.

```
const MemoUser = React.memo(function User({ name }) {
  return <p>{name}</p>;
});

```

### why we use arrow function, which issue is fixed in arrow fun, compare both
Arrow functions (()=>{}) were introduced in ES6, and they solve two main issues that existed with normal functions:
this Binding Issue

In regular functions, this depends on how the function is called (runtime binding). : 
In normal functions, the this keyword is available, but it depends on how the function is called (it’s not fixed). That’s why in React class components, we run into problems.
```
const obj = {
  name: "Alice",
  sayName: function () {
    console.log(this.name);
  },
};

obj.sayName(); // "Alice"
```
So, in a React class method (handleClick()), when you pass it to an event handler (onClick={this.handleClick}), it loses its binding, so this becomes undefined.

In arrow functions, this is lexically bound → it takes this from the surrounding scope (where it was defined). : 
Arrow functions don’t have their own this.
Instead, they inherit this from the surrounding scope.
In a class, that surrounding scope is the class instance → so this correctly points to the component.

=> In React class components, we use arrow functions (or binding in constructor) to make sure this always refers to the component instance, so we can access this.state, this.props, etc.

Example : 

```
class User {
  constructor(name) {
    this.name = name;
  }

// access using normal function
  printName() {
    setTimeout(function () {
      console.log(this.name); // ❌ undefined, because `this` refers to window/global
    }, 1000);
  }
}

// access using arrow function 

 printName() {
    setTimeout(() => {
      console.log(this.name); // ✅ "Alice", because arrow fn uses lexical `this`
    }, 1000);
  }
}

new User("Alice").printName();
````
2. Shorter Syntax
Arrow functions reduce boilerplate.

Especially useful in callbacks (map, filter, event handlers).

```
// Normal function
const numbers = [1, 2, 3].map(function (n) {
  return n * 2;
});

// Arrow function
const numbers = [1, 2, 3].map(n => n * 2);

```
### Common Ways to Transfer Data Between Components
1. Props (Parent → Child)

Easiest and most common.

Best for small apps and direct relationships.

Problem: Prop drilling → passing props through many levels just to reach a deep child.

✅ Use when: Few components, shallow tree.

```
// Parent
function Parent() {
  const message = "Hello from Parent!";
  return <Child text={message} />;
}

// Child
function Child({ text }) {
  return <h2>{text}</h2>;
}

```

2. Callback Functions (Child → Parent)

Parent passes a function, child calls it to send data back.

Good for small-scale communication.

Still limited if many levels deep.

✅ Use when: Localized communication.

3. Lift State Up (Sibling → Sibling)

Move shared state to their common parent.

Both children read/write via parent.

Works fine in small apps, but not scalable.

✅ Use when: Few siblings.

4. Context API (Global State – Built-in) ✅ (Most Common for Medium Apps)

Provides a way to share data across all components without prop drilling.

Best for theme, user authentication, language, global settings.

Easy to use, built into React (no extra library).
```
const UserContext = React.createContext();

function App() {
  return (
    <UserContext.Provider value="Suraj">
      <Child />
    </UserContext.Provider>
  );
}

function Child() {
  const user = React.useContext(UserContext);
  return <h2>Hello {user}</h2>;
}

```
✅ Best & Commonly Used

Small apps → Props + Callbacks (simple, fast).

Medium apps → Context API (most common, easy, built-in).

Large apps → Redux or Zustand (scalable, enterprise-level).

***

<img width="648" height="387" alt="image" src="https://github.com/user-attachments/assets/bb38fcf5-8436-4f3f-a2aa-3fe02544881d" />


## What is React?
React is a front-end JavaScript library.

**React was developed by the Facebook Software Engineer Jordan Walke.**

**React is also known as React.js or ReactJS.**

**React is a tool for building UI components.**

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

### What is JSX?
JSX stands for JavaScript XML.
JSX allows us to write HTML in React.
JSX makes it easier to write and add HTML in React.

### Virtual DOM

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
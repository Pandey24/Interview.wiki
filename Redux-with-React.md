## 🔹 What is Redux?

Redux is a state management library for JavaScript applications.
In React, it helps you manage global state (data that needs to be shared across multiple components).

👉 Without Redux, you might pass props down through many layers (called "prop drilling"). Redux provides a central store so all components can access/update state easily.

### Core Concepts of Redux

=> install npm install @reduxjs/toolkit react-redux

1. Store

A single object that holds the entire app’s state.

Example:

```
{
  user: { name: "John", loggedIn: true },
  cart: [ { id: 1, name: "Book" } ]
}

```
2. Action

An object that describes what happened.

Example:
```
{ type: "ADD_TO_CART", payload: { id: 2, name: "Pen" } }

```
3. Reducer

A pure function that takes the current state and an action, then returns the new state.

Example:
```
function cartReducer(state = [], action) {
  switch (action.type) {
    case "ADD_TO_CART":
      return [...state, action.payload];
    default:
      return state;
  }
}

```
4. Dispatch

The function used to send actions to the reducer.
```
dispatch({ type: "ADD_TO_CART", payload: { id: 3, name: "Pencil" } });

```

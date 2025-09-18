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

```
// store/cartSlice.js
import { createSlice } from "@reduxjs/toolkit";

const cartSlice = createSlice({
  name: "cart",
  initialState: [],
  reducers: {
    addToCart: (state, action) => {
      state.push(action.payload); // Redux Toolkit uses Immer (can mutate safely)
    },
    removeFromCart: (state, action) => {
      return state.filter(item => item.id !== action.payload);
    }
  }
});

export const { addToCart, removeFromCart } = cartSlice.actions;
export default cartSlice.reducer;


***


// store/store.js
import { configureStore } from "@reduxjs/toolkit";
import cartReducer from "./cartSlice";

const store = configureStore({
  reducer: {
    cart: cartReducer
  }
});

export default store;

***


// index.js
import React from "react";
import ReactDOM from "react-dom";
import { Provider } from "react-redux";
import store from "./store/store";
import App from "./App";

ReactDOM.render(
  <Provider store={store}>
    <App />
  </Provider>,
  document.getElementById("root")
);



***

// App.js
import React from "react";
import { useSelector, useDispatch } from "react-redux";
import { addToCart, removeFromCart } from "./store/cartSlice";

function App() {
  const cart = useSelector((state) => state.cart); // access store
  const dispatch = useDispatch();

  return (
    <div>
      <h2>🛒 Shopping Cart</h2>
      <button onClick={() => dispatch(addToCart({ id: 1, name: "Book" }))}>
        Add Book
      </button>
      <button onClick={() => dispatch(addToCart({ id: 2, name: "Pen" }))}>
        Add Pen
      </button>

      <ul>
        {cart.map((item) => (
          <li key={item.id}>
            {item.name}{" "}
            <button onClick={() => dispatch(removeFromCart(item.id))}>❌</button>
          </li>
        ))}
      </ul>
    </div>
  );
}

export default App;

```
### Redux Flow in React

* Component → dispatch(action)

* Reducer → updates state based on action

* Store → holds the updated state

Components subscribed via useSelector re-render automatically

⚡ When to Use Redux?

* Large apps with lots of shared state

* When props drilling becomes messy

* Multiple components need access to the same data
 
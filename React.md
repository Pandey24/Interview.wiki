🔹 What are React Hooks?

Hooks are functions that let you use React features (like state, lifecycle methods, etc.) inside functional components.

### Commonly Used Hooks

useState → To manage state (variables that change over time).

useEffect → To handle side effects (API calls, subscriptions, updating DOM).

useContext → To use context values without Consumer.

useRef → To access/manipulate DOM elements directly.

useReducer → For complex state logic (like Redux but inside component).

[React Hooks Code Example ](https://github.com/Pandey24/Interview/wiki/ReactCode)

🔹 What is useMemo?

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
 
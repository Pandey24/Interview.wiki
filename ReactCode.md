### useState, useEffect

```react
import React, { useState, useEffect } from "react";

function Counter() {
  // useState returns [value, function to update value]
  const [count, setCount] = useState(0);

  // useEffect runs after render (like componentDidMount/Update)
  useEffect(() => {
    console.log(`You clicked ${count} times`);
    
    // optional cleanup (like componentWillUnmount)
    return () => {
      console.log("Cleaning up...");
    };
  }, [count]); // runs only when 'count' changes

  return (
    <div className="p-4">
      <h2>Counter Example</h2>
      <p>You clicked {count} times</p>
      <button onClick={() => setCount(count + 1)} className="px-4 py-2 bg-blue-500 text-white rounded">
        Click Me
      </button>
    </div>
  );
}

export default Counter;
```

### useRef 

```
import React, { useRef } from "react";

function InputFocus() {
  const inputRef = useRef(null);

  const handleFocus = () => {
    inputRef.current.focus(); // directly focus input
  };

  return (
    <div>
      <input ref={inputRef} type="text" placeholder="Type here..." />
      <button onClick={handleFocus}>Focus Input</button>
    </div>
  );
}

export default InputFocus;
```
### useMemo

```
import React, { useState, useMemo } from "react";

function ExpensiveCalculationComponent() {
  const [count, setCount] = useState(0);
  const [dark, setDark] = useState(false);

  // ✅ only recalculates when 'count' changes
  const doubleCount = useMemo(() => {
    console.log("Calculating...");
    for (let i = 0; i < 1000000000; i++) {} // heavy loop
    return count * 2;
  }, [count]);

  const themeStyles = useMemo(() => {
    return {
      backgroundColor: dark ? "black" : "white",
      color: dark ? "white" : "black",
      padding: "10px",
    };
  }, [dark]);

  return (
    <div>
      <h2>With useMemo</h2>
      <button onClick={() => setCount(count + 1)}>Increment</button>
      <button onClick={() => setDark(!dark)}>Toggle Theme</button>
      <div style={themeStyles}>{doubleCount}</div>
    </div>
  );
}


```



### Higher-Order Component (HOC)
 
```
function withLoader(Component) {
  return function WrappedComponent({ data }) {
    if (!data) return <p>Loading...</p>;
    return <Component data={data} />;
  };
}

// Reuse the HOC
const UserList = withLoader(({ data }) => (
  <ul>{data.map(u => <li key={u.id}>{u.name}</li>)}</ul>
));

const ProductList = withLoader(({ data }) => (
  <ul>{data.map(p => <li key={p.id}>{p.name}</li>)}</ul>
));

```

### Testing in React

```
//Simple Component Counter.jsx

import React from "react";

export default function Counter() {
  const [count, setCount] = React.useState(0);
  return (
    <div>
      <p aria-label="count">Count: {count}</p>
      <button onClick={() => setCount(c => c + 1)}>Increment</button>
    </div>
  );
}

-----------------------------
//write code in  Counter.test.jsx

import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import Counter from "./Counter";
import "@testing-library/jest-dom";

test("increments when button clicked", async () => {
  render(<Counter />);                    // Arrange
  const btn = screen.getByRole("button"); // Act
  await userEvent.click(btn);
  expect(screen.getByLabelText("count")).toHaveTextContent("Count: 1"); // Assert
});


```

### 🔑 Authentication vs Authorization

```
// 1. Login & Get Token

import axios from "axios";

async function login(username, password) {
  const response = await axios.post("/api/login", { username, password });
  localStorage.setItem("token", response.data.token); // Save JWT
}

//2. Attach Token to Requests

axios.interceptors.request.use(config => {
  const token = localStorage.getItem("token");
  if (token) {
    config.headers.Authorization = `Bearer ${token}`;
  }
  return config;
});


//3. Protect Routes with React Router

import { Navigate } from "react-router-dom";

function PrivateRoute({ children }) {
  const token = localStorage.getItem("token");
  return token ? children : <Navigate to="/login" />;
}


<Routes>
  <Route path="/dashboard" element={<PrivateRoute><Dashboard /></PrivateRoute>} />
</Routes>


//4. Handle Authorization (Role-Based)
import jwt_decode from "jwt-decode";

function AdminRoute({ children }) {
  const token = localStorage.getItem("token");
  if (!token) return <Navigate to="/login" />;
  
  const user = jwt_decode(token);
  return user.role === "admin" ? children : <h3>Access Denied</h3>;
}

```

### PureComponent


```jsx
import React, { PureComponent } from "react";

class Child extends PureComponent {
  render() {
    console.log("Child rendered");
    return <h2>Hello {this.props.name}</h2>;
  }
}

class App extends React.Component {
  state = { name: "Suraj" };

  render() {
    return (
      <div>
        <Child name={this.state.name} />
        <button onClick={() => this.setState({ name: "Suraj" })}>
          Update Name
        </button>
      </div>
    );
  }
}

export default App;
```

---

### 🔎 Explanation:

* If you click **Update Name**, React will call `setState`.
* Normally, this causes a re-render, but since `name` didn’t change, `PureComponent` **prevents re-rendering** of `Child`.
* If we used **`Component`** instead of **`PureComponent`**, `Child` would re-render even if the value is the same.

### 🔹 Example of Lasy loading ..
```
import React, { Suspense } from "react";

// Lazy load component
const About = React.lazy(() => import("./About"));

function App() {
  return (
    <div>
      <h1>My App</h1>

      {/* Suspense is required to handle lazy components */}
      <Suspense fallback={<div>Loading...</div>}>
        <About />
      </Suspense>
    </div>
  );
}

export default App;

```

✅ Here,

The About component will not be included in the main bundle.
It will only load when needed.


### 🔹 Example in React using useReducer

```
import React, { useReducer } from "react";

// Step 1: Create reducer function
function reducer(state, action) {
  switch (action.type) {
    case "INCREMENT":
      return { count: state.count + 1 };
    case "DECREMENT":
      return { count: state.count - 1 };
    default:
      return state;
  }
}

// Step 2: Use it in a component
function Counter() {
  const [state, dispatch] = useReducer(reducer, { count: 0 });

  return (
    <div>
      <p>Count: {state.count}</p>
      <button onClick={() => dispatch({ type: "INCREMENT" })}>+</button>
      <button onClick={() => dispatch({ type: "DECREMENT" })}>-</button>
    </div>
  );
}

export default Counter;

```
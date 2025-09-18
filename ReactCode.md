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



### Example: Redux with React

install => npm install @reduxjs/toolkit react-redux

```

```

###

```
```

###

```
```

###

```
```
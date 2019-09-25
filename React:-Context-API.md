There is a current problem we have with siblings passing state to each other, currently we need the the parent element to send down state through props. Context provides a way to share values like these between components without having to explicitly pass a prop through every level of the tree through global state using provider and consumer.

Context is primarily used when some data needs to be accessible by many components at different nesting levels. Apply it sparingly because it makes component reuse more difficult.

#### API
##### React.createContext
```
const MyContext = React.createContext(defaultValue);
```
This creates a Context object. When React renders a component that subscribes to this Context object it will read the current context value from the closest matching `Provider` above it in the tree.

The `defaultValue` argument is only used when a component does not have a matching Provider above it in the tree. This can be helpful for testing components in isolation without wrapping them. Note: passing `undefined` as a Provider value does not cause consuming components to use `defaultValue`.


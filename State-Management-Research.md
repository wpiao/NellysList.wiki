# State Management Research
## Hooks VS Redux
- useReducer has its own separate reducer and dispatch function
- Redux creates ONE global state container with ONE reducer and ONE dispatch function
- Redux has built-in middleware such as action logging, handling side-effects, async logic

## General use cases
- Use useState for basic and simple/small size applications.
- Use useState + useReducer + useContext for advanced/medium size applications.
- Use useState/useReducer + Redux for complex/large size applications.

## Hooks
Pros
- Less boilerplate
- Faster development (up to a point, for smaller and medium-sized apps)
- Major refactors can become less complex and painful
- More control, but you have to account for performance issues associated with massive re-renders
- Better if you need to sprinkle pieces of state here and there
- Part of the React core API

Cons
- Less developer tool support
- No standard global state object
- Less resources and conventions
- Not great for developers new to React that benefit from the structure that Redux provides
- Difficult to extract and pass only relevant data for larger applications

> "To expand on those new to React who are starting work on an existing project, hooks have the potential to be less overwhelming and jargon-ridden. So, for small to medium-sized apps, new developers would probably fair better blind with hooks than Redux."

## Resources
- https://www.robinwieruch.de/redux-vs-usereducer
- https://testdriven.io/blog/react-hooks-advanced/

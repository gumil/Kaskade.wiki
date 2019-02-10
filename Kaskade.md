Kaskade is a predictable state container with simplicity in mind. It does not rely on external dependency to enforce the unidirectional flow. It has three main components which are the **Action**, **State**, and **Reducer**. It takes the actions and pass them to the reducer with the current state to output a new state.

![](https://raw.githubusercontent.com/gumil/Kaskade/master/art/kaskade-detail.svg?sanitize=true)

## Main Components
### **[Action](https://github.com/gumil/Kaskade/wiki/Action)**
An action is a representation of anything that requires interaction from the client. A common example is a button click.
### **[State](https://github.com/gumil/Kaskade/wiki/State)**
A state is a representation of your client. It is immutable so every state that comes out in Kaskade is a new state.
### **[Reducer](https://github.com/gumil/Kaskade/wiki/Reducer)**
Reducer is a function that takes the current state and an action and returns a new state. This new state would then be saved as the current state to be used on the next call to the reducer.
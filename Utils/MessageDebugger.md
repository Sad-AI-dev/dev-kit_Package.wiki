*class in: [Utils](utils) /*
 *Inherits from: [MonoBehaviour](https://docs.unity3d.com/ScriptReference/MonoBehaviour.html)*

# Message Debugger
A class for debugging, particularly usefull for debugging UnityEvents.  

## Public Methods

- **DebugMessage**(msg *string*)  
Debugs the *msg*.  
Has various varients that allow for value debugging. It is suggested to use these with *Dynamic Variable* in Unity Events.

- **DebugMessageGeneric**(T *input*)  
Debugs the value of *input* using *ToString()*.
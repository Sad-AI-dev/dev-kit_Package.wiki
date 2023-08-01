*class in: [Behaviours](behaviours) /*
 *Inherits from: [MonoBehaviour](https://docs.unity3d.com/ScriptReference/MonoBehaviour.html)*

# Mover
The mover moves the gameObject the behaviour is attached to in a predifined local direction. 
Use the *StartMove* and *StopMove* functions to start and end moving respectively.  

[[/Img/Behaviours/World_Behaviours/MoverInspector.PNG]]

## Properties

- *public* **Move Direction** *Vector3*  
Determines (in local space) which direction the object travels. This value is normalized on start.

- *public* **Move Speed** *float*  
Determines how fast the object moves.

- *private* **Move on Start** *bool*  
If set to true, start moving when *Start* is Invoked. When set to false, the object only starts moving after *StartMove* is Invoked.

## Public Methods

- **StartMove**()  
Used to start moving.

- **StopMove**()  
Used to stop moving.
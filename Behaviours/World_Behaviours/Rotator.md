*class in: [Behaviours](behaviours) /*
 *Inherits from: [MonoBehaviour](https://docs.unity3d.com/ScriptReference/MonoBehaviour.html)*

# Rotator
The rotator rotates the gameObject the behaviour is attached to in a predifined local direction.

[[/Img/Behaviours/World_Behaviours/RotatorInspector.PNG]]

## Properties

- *public* **Rotate Direction** *Vector3*  
Determines (in local space) which direction the object rotates in and how fast.

- *private* **Rotate on Start** *bool*  
If set the true, start rotating when *Start* is Invoked. When set the false, the object only starts rotating after *StartRotate* is Invoked.

## Public Methods

- **StartRotate**()  
Used to start rotating.

- **StopRotate**()  
Used to stop rotating.
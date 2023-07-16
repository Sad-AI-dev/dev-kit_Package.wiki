*class in: [Controllers](controllers) /*
 *Inherits from: [MonoBehaviour](https://docs.unity3d.com/ScriptReference/MonoBehaviour.html)*

# Platformer 3D Character Controller
A controller for 3D platforming using the Character Controller component.  

## Properties

- *public* **Top Speed** *float*  
Dictates the top speed.
- *public* **Acceleration** *float*  
Dictates how fast the controller reached max velocity.
- *public* **Deceleration** *float*  
Dictates how fast the controller slows down.
- *public* **On Move Dir Changed** *UnityEvent\<Vector2\>*  
Event that is invoked when the move direction chances, passes Vector2 move direction as a parameter.  

- *public* **Jump Height** *float*  
Dictates how high the controller jumps.  
- *public* **Gravity** *float*  
Dictates the gravity on the controller.

- *public* **Jump Buffer Time** *float*  
Dictates the size of the jump input buffer. Jump buffer is used to allow the controller to retroactively jump if they input jump a bit before landing.
- *public* **Coyote Time** *float*  
Dictates the length of coyote time. Coyote time allows the controller to jump just after falling off a platform.  

## Public Methods

- **SetMoveDir**(input *Vector2*)  
Used to set which direction the controller should move in.

- **Jump**()  
Used to jump. Checks internally if controller is allowed to jump.

<!--- links -->
[controllers]: https://github.com/Sad-AI-dev/dev-kit_Package/wiki/Controllers
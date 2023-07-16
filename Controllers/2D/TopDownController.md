*class in: [Controllers](controllers) /*
 *Inherits from: [MonoBehaviour](https://docs.unity3d.com/ScriptReference/MonoBehaviour.html)*

# Top Down Controller
A controller with simple top down 2D controls.  

## Properties

- *public* **Top Speed** *float*  
Dictates the max velocity.
- *public* **Acceleration** *float*  
Dictates how fast the controller reached top speed.

- *public* **On Change Move Dir** *UnityEvent\<Vector2\>*  
Event that is invoked when the move direction chances, passes Vector2 move direction as a parameter.

- *public* **Mode** *enum*  
Determines the way movement is handled. Has 3 modes:
    - *Set Position*: Directly sets the position of the controller.
    - *Set Velocity*: Directly sets the velocity of the rigidbody2D attached to the object.
    - *Use Force*: Uses the AddForce function on the rigidbody2D attached to the object.
    
## Public Methods

- **SetMoveDir**(input *Vector2*)  
Used to set which direction the controller should move in.

<!--- Links -->
[controllers]: https://github.com/Sad-AI-dev/dev-kit_Package/wiki/Controllers
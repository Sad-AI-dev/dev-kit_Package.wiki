*class in: [Controllers](controllers) /*
 *Inherits from: [MonoBehaviour](https://docs.unity3d.com/ScriptReference/MonoBehaviour.html)*

# Platformer 2D
A controller with simple 2D platforming controls.  

## Properties
- *public* **Top Speed** *float*  
Dictates the max velocity.
- *public* **Acceleration** *float*  
Dictates how fast the controller reached max velocity.
- *public* **Deceleration** *float*  
Dictates how fast the controller slows down.
- *private* **Facing Left** *bool*  
Determines which way the controller is facing, can be used to set the starting facing direction.  
Use *IsFacingLeft* to check if controller is facing left.
- *public* **Is Facing Left** *bool*
Get only. Returns if the controller is facing left.

- *public* **Jump Height** *float*  
Dictates how high the controller jumps.
- *public* **Rise Grav** *float*  
Sets the gravity while rising during a jump. This gravity will be used until the jump button is released or the jump reached the peak of its arc.
- *public* **Fall Grav** *float*  
Sets the gravity while falling during a jump.  

- *public* **Jump Buffer Time** *float*  
Dictates the size of the jump input buffer. Jump buffer is used to allow the controller to retroactively jump if they input jump a bit before landing.
- *public* **Coyote Time** *float*  
Dictates the length of coyote time. Coyote time allows the controller to jump just after falling off a platform.  

- *public* **Ground Detector** *GroundDetector2D*  
A reference to the ground detector that should be used.

## Public Methods

- **SetMoveDir**(input *float*)  
Used to set which direction the controller should move in. Also accepts *Vector2* as input, y value is ignored.

- **StartJump**()  
Used to start a jump, recommended to be bound to an OnButtonDown event.

- **EndJump**()  
Used to end a jump. Activates the fall grav. Recommended to be bound to an OnButtonUp event.

<!--- Links -->
[controllers]: https://github.com/Sad-AI-dev/dev-kit_Package/wiki/Controllers
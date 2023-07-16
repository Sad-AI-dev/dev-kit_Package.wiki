*class in: [Controllers](controllers) /*
 *Inherits from: [MonoBehaviour](https://docs.unity3d.com/ScriptReference/MonoBehaviour.html)*

# Drone Controller
A controller for 3 axis 3D movement.  

## Properties

- *public* **Hor Top Speed** *float*  
Dictates the top speed on the horizontal axis.
- *public* **Hor Acceleration** *float*  
Dictates how fast the controller reached max velocity on the horizontal axis.
- *public* **Hor Deceleration** *float*  
Dictates how fast the controller slows down on the horizontal axis.
- *public* **On Change Hor Move Dir** *UnityEvent\<Vector2\>*  
Event that is invoked when the horizontal move direction changes, passes *Vector2* move direction as a parameter.  

- *public* **Ver Top Speed** *float*  
Dictates the top speed on the vertical axis.
- *public* **Ver Acceleration** *float*  
Dictates how fast the controller reached max velocity on the vertical axis.
- *public* **Ver Deceleration** *float*  
Dictates how fast the controller slows down on the vertical axis.
- *public* **On Change Ver Move Dir** *UnityEvent\<Vector2\>*  
Event that is invoked when the vertical move direction changes, passes *float* move direction as a parameter 

## Public Methods

- **SetHorMoveDir**(dir *Vector2*)  
Used to set which direction the controller should move in on the horizontal axis. The x value represents left to right and the y value forward to backward.

- **SetVerMoveDir**(dir *float*)  
used to set which direction the controller should move in on the vertical axis. A negative value represents down and a postive value represents up.

<!--- Links -->
[controllers]: https://github.com/Sad-AI-dev/dev-kit_Package/wiki/Controllers
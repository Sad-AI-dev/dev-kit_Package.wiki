*class in: [Behaviours](behaviours) /*
 *Inherits from: [MonoBehaviour](https://docs.unity3d.com/ScriptReference/MonoBehaviour.html)*

# Camera Shaker
The Camera shaker is a behaviour that emulates camera shake.  
To use this behaviour, add the component to a GameObject that has the Camera component.

## Public Methods

- **ShakeCamera**(duration *float*, magnitude *float*)  
Used to add camera shake. Shakes the gameObject for *duration* in seconds.  
*magnitude* determines the severity of the shake effect.

## Developer Notes
This behaviour manipulates the Transform's *local* position.  
To prevent issues with camera movement, it is recommended to move the camera by moving its parent Transform.
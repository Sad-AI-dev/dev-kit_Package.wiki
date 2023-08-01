*class in: [Behaviours](behaviours) /*
 *Inherits from: [MonoBehaviour](https://docs.unity3d.com/ScriptReference/MonoBehaviour.html)*

# UI Toggle Mover
Used to move the rect transform that the toggle mover is attached to between two defined positions, 
the position of the rect transform is considered the start position on *Start*.  

[[/Img/Behaviours/UI_Behaviours/UIToggleMoverInspector.PNG]]

## Properties

- *private* **End Position** *RectTransform*  
Destination to travel towards.

- *public* **Move Mode** *enum*  
Dictates how the rect transform travels to the target destination, has the following options:
    - *Linear*: Moves towards the target destination linearly.
    - *Lerp*: Moves towards the target smoothly using linear interpolation.
    
- *public* **Move Speed** *float*  
Determines how fast the rect transform travels.

- *private* **Move on Start** *bool*  
When set to true, the object will start moving when *Start* is Invoked. When false, this does nothing.

## Public Methods

- **StartMove**()  
Used to start moving to the other destination.
*class in: [Controllers](controllers) /*
 *Inherits from: [MonoBehaviour](https://docs.unity3d.com/ScriptReference/MonoBehaviour.html)*

# Mouse Input Receiver
Allows to set up mouse inputs in the editor.  
It supports button inputs, scroll wheel inputs and mouse movement.  
The Mouse Input Receiver **stops reading inputs** when Timescale is set to 0.  

[[/Img/Controllers/InputReceivers/MouseInputReceiverInspector.PNG]]

## Properties

- *public* **Button Inputs** *MouseButtonInput[]*  
This array stores all mouse button presses being detected.

- *public* **On Scroll Wheel Input** *UnityEvent\<float\>*  
Invokes every frame. Passes the change in the scroll wheel as a *float* parameter.

- *public* **On Mouse Move** *UnityEvent\<Vector2\>*  
Invokes every frame. Passes the amount the mouse moved as a *Vector2* parameter.

## Data Types

### Mouse Button Input
[[/Img/Controllers/InputReceivers/MouseButtonInputInspector.PNG]]

Mouse Button Inputs are used to detect and act on buttons being pressed on the mouse.  
It has the following features:  

- *public* **Name** *string*  
Used for orginazational purposes in the editor.  
Has no effect on functionality.

- *public* **On Button Down** *UnityEvent*  
Invokes when a monitored button is pressed down for the first frame.

- *public* **On Button Held** *UnityEvent*  
Invokes when a monitored button is pressed.

- *public* **On Button Up** *UnityEvent*  
Invokes when a monitored button is released.

- *public* **Input Codes** *int[]*  
Holds a list of codes that represent what buttons should be monitored.  
Which code represents which button may differ per mouse, but the following always represent the same buttons:  
	- 0 = left mouse button
	- 1 = right mouse button
	- 2 = scroll wheel button (represents pressing down the scroll wheel)  
Other codes often represent side buttons.  

## Developer Notes
**A Note On Button Inputs**  
Due to the nature of tracking multiple buttons at a time, some compromises were made:  
When monitoring multiple buttons, once an input has been detected, subsequent buttons will be ignored for that button input.
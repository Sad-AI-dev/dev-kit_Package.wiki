*class in: [Controllers](controllers) /*
 *Inherits from: [MonoBehaviour](https://docs.unity3d.com/ScriptReference/MonoBehaviour.html)*

# Universal Input Reciever
Allows for setting up of inputs through the editor.  
It supports keycode inputs and codes from the input manager.
The Input Receiver **stops reading inputs** when *Time.timeScale* is set to 0.

This class does not support code interaction during runtime.

[[/Img/Controllers/InputReceivers/UniversalInputReceiverInspector.PNG]]

## Properties

- *private* **Button Inputs** *List\<ButtonInput\>*  
This list stores all key presses being detected.

- *private* **Axis Inputs** *List\<AxisInput\>*  
This list stores all axis inputs being detected.

- *private* **Directional Inputs** *List\<DirectionalInput\>*  
This list stores all directional inputs being detected.

## Data Types
The input reciever contains 3 seperate input types, each with it's own settings and uses.

### Button Input
[[/Img/Controllers/InputReceivers/ButtonInputInspector.PNG]]  

Button inputs are intended for single button inputs, and has the following properties:

- *public* **Name** *string*  
Used for orginazation in the editor, has no technical purpose.

- *public* **On Button Down** *UnityEvent*  
Invoked when a tracked input is pressed down.
- *public* **On Button Held** *UnityEvent*  
Invoked when a tracked input is held down.
- *public* **On Button Up** *UnityEvent*  
Invoked when a tracked input is released.  
        
- *public* **Codes** *List\<KeyCode\>*  
List of keycodes, these keycodes are tracked for inputs.  
        
- *public* **Button Codes** *List\<string\>*  
List of strings, these are input manager codes that are tracked for inputs.  
 
### Axis Input
[[/Img/Controllers/InputReceivers/AxisInputInspector.PNG]]  

Axis inputs are intended for 2 seperate inputs that act as a singular float axis from -1 to 1. It has the following properties:

- *public* **Name** *string*  
Used for orginazation in the editor, has no technical purpose.

- *public* **Output** *UnityEvent\<float\>*  
Invoked every frame, outputs current axis value.  
        
- *public* **Pos Input** *List\<KeyCode\>*  
List of keycodes, these keycodes are tracked for positive inputs along the axis.
- *public* **Neg Input** *List\<KeyCode\>*  
List of keycodes, these keycodes are tracked for negative inputs along the axis.  
        
- *public* **Axis Codes** *List\<string\>*  
List of strings, these are input manager codes that are tracked for inputs.  
        
- *public* **Read Mouse Scroll Wheel** *bool*  
[Marked for Deprication]  
When set to true, reads the mouse scroll wheel as input source. Scrolling up is represented as positive and down as negative.

### Directional Input
[[/Img/Controllers/InputReceivers/DirectionalInputInspector.PNG]]  

Directional inputs are intended for 4 seperate inputs that act as a singular Vector2 from (-1, -1) to (1, 1). It has the following properties:

- *public* **Name** *string*  
Used for orginazation in the editor, has no technical purpose.
- *public* **Output** *UnityEvent\<Vector2\>*  
Invoked every frame, outputs current directional value.  
        
- *public* **X Pos Input** *List\<KeyCode\>*  
List of keycodes, these keycodes are tracked for positive inputs along the X axis.
- *public* **X Neg Input** *List\<KeyCode\>*  
List of keycodes, these keycodes are tracked for negative inputs along the X axis.
- *public* **Y Pos Input** *List\<KeyCode\>*  
List of keycodes, these keycodes are tracked for positive inputs along the Y axis.
- *public* **Y Neg Input** *List\<KeyCode\>*  
List of keycodes, these keycodes are tracked for negative inputs along the Y axis.  
        
- *public* **X axis Codes** *List\<string\>*  
List of strings, these are input manager codes that are tracked for inputs along the X axis.
- *public* **Y axis Codes** *List\<string\>*  
List of strings, these are input manager codes that are tracked for inputs along the Y axis.  

## Developer Notes

**A quick note on input reading**  
Due to the nature of tracking multiple inputs at a time, some compromises were made:  
For button inputs, *on button down* and *on button up* can both be Invoked once per frame.  
For axis inputs and directional inputs, when multiple changes are detected on an axis, the input furthest from neutral (0) will be used.
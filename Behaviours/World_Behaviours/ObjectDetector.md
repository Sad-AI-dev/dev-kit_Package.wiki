*class in: [Behaviours](behaviours) /*
 *Inherits from: [MonoBehaviour](https://docs.unity3d.com/ScriptReference/MonoBehaviour.html)*

# Object Detector
Used to detect if something is overlapping with an attached (2D) trigger collider.  

[[/Img/Behaviours/World_Behaviours/ObjectDetectorInspector.PNG]]

## Properties

- *public* **On Detect First Object** *UnityEvent*  
Event that is Invoked when the first object is found.
- *public* **On Detect Object** *UnityEvent*  
Event that is Invoked every time a object is detected.
- *public* **On Leave Last Object** *UnityEvent*  
Event that is Invoked when last object goes out of range.  

- *public* **Filter Mode** *enum*
Determines how detected objects are filtered.
It has 3 modes:
	- *None*: objects will not be filtered.
	- *WhiteList*: objects will be ignored, unless their tag is in the *tagsToFilter* list.
	- *BlackList*: objects will be ignored if their tag is in the *tagsToFilter* list.

- *public* **Tags To Filter** *List\<string\>*  
Only used when *filterMode* is set to *WhiteList* or *BlackList*.  
List of tags that are filtered.

## Developer Notes
**A quick note on use with Controllers**  
Controllers always setup event listeners on their own for the object detectors. The Unity Events are purely for custom behaviour.
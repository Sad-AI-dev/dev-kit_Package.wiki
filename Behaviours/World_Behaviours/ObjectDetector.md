*class in: [Behaviours](behaviours) /*
 *Inherits from: [MonoBehaviour](https://docs.unity3d.com/ScriptReference/MonoBehaviour.html)*

# Object Detector
Used to detect if something is overlapping with an attached (2D) trigger collider.  

## Properties

- *public* **On Detect First Object** *UnityEvent*  
Event that is Invoked when the first object is found.
- *public* **On Detect Object** *UnityEvent*  
Event that is Invoked every time a object is detected.
- *public* **On Leave Last Object** *UnityEvent*  
Event that is Invoked when last object goes out of range.  

- *public* **Whitelist Tags** *List\<string\>*  
List of tags that are allowed when an object is detected.
- *public* **Blacklist Tags** *List\<string\>*  
List of tags that are ignored when an object is detected.  
Only used when *Whitelist Tags* is empty.

## Developer Notes
**A quick note on use with Controllers**  
Controllers always setup event listeners on their own for the object detectors. The Unity Events are purely for custom behaviour.
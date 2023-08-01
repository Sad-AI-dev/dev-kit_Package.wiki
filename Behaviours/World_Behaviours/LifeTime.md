*class in: [Behaviours](behaviours) /*
 *Inherits from: [MonoBehaviour](https://docs.unity3d.com/ScriptReference/MonoBehaviour.html)*

# LifeTime
The life time behaviour deactivates or destroys a gameobject after a set time.  

[[/Img/Behaviours/World_Behaviours/LifeTimeInspector.PNG]]

## Properties

- *public* **Life Time** *float*  
Determines how long, in seconds, before the object is destroyed or deactivated.

- *private* **Destroy On Life Time End** *bool*  
When set to *true*, the game object will be destroyed when the timer runs out.  
When set to *false*, the game object will be disabled when the timer runs out.

- *private* **On Life Time End** *UnityEvent*  
This event is invoked when the timer runs out.
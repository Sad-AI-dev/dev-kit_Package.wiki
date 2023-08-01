*class in: [WaveSpawner](waveSpawner) /*
 *Inherits from: [Scriptable Object](https://docs.unity3d.com/ScriptReference/ScriptableObject.html)*

# Wave Content SO
This scriptable object stores the information for an individual wave.  
Objects are spawned in the same order as the scriptable object.  

[[/Img/Behaviours/World_Behaviours/WaveContentSOInspector.PNG]]

## Properties

- *public* **Wave Content** *List\<ObjectGroup\>*  
The list storing all information for the wave.  

## Data Types
### Object Group
The ObjectGroup stores the contents of a collection of objects. Multiple of these make up a wave.
Each ObjectGroup has the following properties:

- *public* **Prefab** *GameObject*  
A prefab of the object that should be spawned.
- *public* **Count** *int*  
The amount of this prefab to be spawned.

- *public* **Next Object Delay** *float*  
The amount of time the behaviour waits between spawning each individual object.
- *public* **Next Group Delay** *float*  
The amount of time the behaviour waits before it starts spawning the next element in the list.
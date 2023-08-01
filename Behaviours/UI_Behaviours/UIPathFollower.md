*class in: [Behaviours](behaviours) /*
 *Inherits from: [MonoBehaviour](https://docs.unity3d.com/ScriptReference/MonoBehaviour.html)*

# UI Path Follower
The UI Path Follower moves the rect transform along a predefined list of rect transforms.  

[[/Img/Behaviours/UI_Behaviours/UIPathFollowerInspector.PNG]]

## Properties

- *private* **Move on Start** *bool*  
When set to true, the object will start following the path when *Start* is Invoked. When false, this does nothing.

- *public* **Move Speed** *float*  
Determines how fast the rect transform travels along the path.

- *public* **Step Mode** *enum*  
Dictates how many steps are taken along the path before automatically stopping 
when *Startmove* is Invoked, has the following options:
    - *Step*: the object stops after reaching the next point along the path.
    - *Cycle*: the object stops after reaching the final point along the path.
    - *Continuous*: the object never stops unless *StopMove* is Invoked.

- *public* **Loop Mode** *enum*
Dictates how the object behaves after reaching the final point along the path, has the following options:
    - *Reset*: the object is teleported back to the first point.
    - *Loop*: the object travels back to the first point.
    - *Bounce*: the object travels back through the path in reverse order.

- *public* **Path** *List\<Path Point\>*  
A list that holds the points that make up the path that the object will follow. 

## Editor Properties
The following features are to speed up development and don't influence the functionality of the behaviour in any way.

- *private* **Path Holder** *RectTransform*
Used for the auto compile feature. The auto compile feature takes every direct child under this transform and adds them to the path list.

- ***Refresh Path Points*** *Inspector Button*  
Clicking this will reset the spawn points list, after that, it takes every direct child under the Path Holder transform 
and adds them to the path list.

## Public Methods

- **StartMove**()  
Used to start following the path.

- **StopMove**()  
Used to stop following the path.

## Data Types
### Path Point
[[/Img/Behaviours/UI_Behaviours/PathPointInspector.PNG]]  

Path Points store information about a specific point in a path.
Each point in the path has the following properties:

- *public* **Transform** *RectTransform*  
Defines the point along the path.
- *public* **Delay** *float*  
Amount of time to wait before being able to move on to the next point.
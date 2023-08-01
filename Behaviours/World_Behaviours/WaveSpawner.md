*class in: [Behaviours](behaviours) /*
 *Inherits from: [MonoBehaviour](https://docs.unity3d.com/ScriptReference/MonoBehaviour.html)*

# Wave Spawner 
The Wave Spawner is a behaviour that spawns predetermined sets of prefabs in set waves.  
Data for each wave is stored using [Wave Content SO](waveContentSO).  

[[/Img/Behaviours/World_Behaviours/WaveSpawnerInspector.PNG]]

## Properties

- *private* **Spawn On Start** *bool*  
When set to *true*, SpawnNextWave will be called on start. When set to *false*, does nothing.

- *private* **Activate Mode** *enum*  
Dictates how waves are started, has the following options:
    - *Manual*: each wave must be manually started using the *StartWave* function.
    - *Delay*: the next wave will automatically be started after a configurable delay.

- *public* **On Wave End** *UnityEvent*  
This event invokes when a wave finishes spawning.

- *public* **Waves** *List\<[WaveContentSO](waveContentSO)\>*  
Stores the information for each wave.

- *public* **Spawn Points** *[OptionPicker](optionPicker)\<Transform\>*  
Stores settings for where objects should be spawned.

- *public* **IsSpawning** *bool*  
Shows if the behaviours is currently spawning a wave. Cannot be set.

## Editor Properties
The following features are to speed up development and don't influence the functionality of the behaviour in any way.

- *private* **Point Holder** *Transform*  
Used for the auto compile featuer. The auto compile feature takes every direct child under this transform and adds them to the spawn points list.

- ***Refresh Spawn Points*** *Inspector Button*  
Clicking this will reset the spawn points list, after that, it takes every direct child under the Point Holder transform 
and adds them to the spawn points list.

## Public Methods

- **SpawnNextWave**()  
Used to spawn the next wave.
*class in: [Health Manager System](healthManagerSystem) /*
 *Inherits from: [MonoBehaviour](https://docs.unity3d.com/ScriptReference/MonoBehaviour.html)*

# Health Bar
An abstract class for showing changes in health.  
To create a custom HealthBar, create a script that inherits from this class.  

## Public Methods

- **UpdateHealthBar**(percentage *float*)  
An abstract function to be overwritten.  
*percentage* is a number between 1 and 0, where 1 is full health and 0 is death.
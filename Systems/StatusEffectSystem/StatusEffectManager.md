*class in: [Status Effect System](statusEffectSystem) /*
 *Inherits from: [MonoBehaviour](https://docs.unity3d.com/ScriptReference/MonoBehaviour.html)*

# Status Effect Manager
The status effect manager handles various *[Status Effects](statusEffect)* being applied to a gameObject.  
It also supports multiple applications of the same *[Status Effect](statusEffect)* being applied to a gameObject.

[[/Img/Systems/StatusEffectSystem/StatusEffectManagerInspector.PNG]]

## Properties

- *private* **Status Effects** *UnityDictionary\<string, [StatusEffect](statusEffect)\>*  
UnityDictionary that stores all the currently applied *[Status Effects](statusEffect)*.

- *public* **On Status Effect Added** *UnityEvent\<[StatusEffect](statusEffect)\>*  
Event that is invoked when a new status effect is added to the manager.  
Passes the [Status Effect](statusEffect) that was added as a parameter.

- *public* **On Status Effect Removed** *UnityEvent\<[StatusEffect](statusEffect)\>*  
Event that is invoked when a status effect is removed from the manager.  
Passes the [Status Effect](statusEffect) that was removed as a parameter.

## Public Methods

- **AddStacks**(effect *[StatusEffect](statusEffect)*, stacks *int*)  
Adds a number of stacks equal to *stacks* of the [StatusEffect](statusEffect) *effect*.  
If the *effect* already exists on the manager, adds additional stacks to the existing effect.

- **AddStacks**(effectName *string*, stacks *int*)  
Adds a number of stacks equal to *stacks* to an existing effect with the name *effectName* in the *statusEffects* dictionary.  
If no effect with the name *effectName* is found, no stacks are added.

- **RemoveStacks**(effectName *string*, stacks *int*)  
Removes a number of stacks equal to *stacks* from an existing effect with the name *effectName* in the *statusEffects* dictionary.  
If no effect with the name *effectName* is found, no stacks are removed.

- **ClearEffects**()  
Clears all effects from the manager.

- **ContainsEffect**(effectName *string*) returns *bool*  
Returns *True* is the *statusEffects* dictionary contains a status effect with the name *effectName*.  
Returns *False* if not.
*class in: [Status Effect System](statusEffectSystem)*

# Status Effect
An abstract class for applying a status effect on a gameObject through the *[Status Effect Manager](statusEffectManager)* component.  
To create a custom Status Effect, create a script that inherits from this class.  

## Properties

- *public* *readonly* **Effect Name** *string*  
The name of the status effect. This variable must be set through the constructor.  
This variable is used by the *[Status Effect Manager](statusEffectManager)* to determine if a given Status Effect is already being applied within the system.

- *public* **Stacks** *int*  
The amount of times this status effect has been applied.

- *public* **Owner** *[StatusEffectMangager](statusEffectManager)*  
Determines the object that the status effect has been applied to.  
This is automatically set internally be the *owner* itself.

## Public Methods

- **AddStacks**(stacksToAdd *int*)  
Adds additionaly stacks of the status effect to the *owner*.  
This function is, *and should*, only be called internally by the *owner*.  
To add more stacks of a status effect, call the *AddStacks* function in the *owner*.

- **RemoveStacks**(stacksToRemove *int*)  
Removes stacks of the status effect from the *owner*.  
This function is, *and should*, only be called internally by the *owner*.  
To remove stacks of a status effect, call the *RemoveStacks* function in the *owner*.

## Protected Methods
These methods must be overwritten by any custom class inheriting from the Status Effect class.

- **OnAddEffect**()  
This method is called when the effect is applied for the first time on the *owner*.  
This happenes automatically when the first stack is added to the *owner*.

- **OnRemoveEffect**()  
This method is called when the effect is removed from the *owner*.  
This happenes automatically when the last stack is removed from the *owner*.

- **OnAddStack**()  
This method is called for each stack of the status effect added to the *owner*.  
This includes the 1st stack added.

- **OnRemoveStack**()  
This method is called for each stack of the status effect removed to the *owner*.  
This includes the last stack removed.
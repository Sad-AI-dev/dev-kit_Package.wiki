*class in: [Behaviours](behaviours) /*
 *Inherits from: [MonoBehaviour](https://docs.unity3d.com/ScriptReference/MonoBehaviour.html)*

# Cost Based Activator
The Cost Based Activator is a procedural behaviour that can invoke unity events based on their assigned costs.  
This behaviour is ideal for systems such as procudural wave spawners.  

[[/Img/Behaviours/World_Behaviours/CostBasedActivatorInspector.PNG]]

## Properties

### Activation Settings
These are properties that determine when or how the behaviour is activated.

- *public* **Activate Mode** *enum*  
Determines when behaviour is activated. Has the following options:
    - *Manual*: only activates when Activate() is called.
    - *Interval*: activates periodically. Timing is determined by *Activate Interval Time*.
    
- *public* **Activate Interval Time** *float*  
Only used when *Activate Mode* is set to *Interval*.  
Determines the time the behaviour waits before activating again.

- *public* **Activate On Start** *bool*  
When set to *True*, calls the *Activate* function on start. When false, does nothing.

### Budget Settings
These are properties that form the core behaviour of the class.

- *public* **Budget** *int*  
The budget of the behaviour, which it will use the next time it is activated.  
This is also the starting value for the behaviour.

- *public* **Budget Gain** *int*  
The amount that *Budget* will increase by for the next time the *Activate* function is called.

- *public* **Gain Rampup** *int*  
The amount that *Budget Gain* is increased by the next time Gain Rampup is triggered.

- *public* **Gain Rampup Frequency** *int*  
Determines how often Gain Rampup is triggered. Measured in the amount of times the *Activate* function needs to be invoked before rampup is triggered. For Example: 
    - when set to 0, rampup will never trigger.
    - when set to 1, rampup will trigger every time *Activate* is called.
    - when set to 2, rampup will trigger every other time *Activate* is called.
    - etc...

### Exponential Scaling Settings
These are properties that form the exponential scaling feature.  
The exponential scaling feature allows for increasing the *Budget* exponentially.

- *private* **Enable Exponential Scaling** *bool*  
Setting this to *True* will enable the Exponential Scaling feature.

- *public* **Exponential Rampup** *int*  
When the Exponential Scaling feature is enabled, this determines the amount *BudgetGain* is increased by.

- *public* **Exponential Rampup Frequency** *int*  
When the Exponential Scaling feature is enabled, this determines how often *BudgetGain* gets increased.  
This is measured as once in *n* activations.  
For example, if this is set to 1 or lower, *BudgetGain* will be increased every time *Activate* is called.  
When set to 2, *BudgetGain* will be increased every other time *Activate* is called.

### Budget Spike Settings
These are properties that form the budget spike feature.  
The budget spike feature allows for massively temporarily increasing budget for a single activation.

- *public* **Budget Spike Mode** *enum*  
Determines how the spike feature is activated. Has the following options:
    - None: spike feature will never be activated.
    - Random: spike feature will randomly be activated.
    - Interval: spike feature will be activated once per set interval.
    - Interval_Random: similar to 'Interval', but interval time is randomly picked.

- *public* **Budget Spike Multiplier** *float*  
Determines by how much the *Budget* increases when the budget spike feature is activated.  
The multiplier is the amount the *Budget Gain* is multiplied by, before being added to the *Budget*.

- *public* **Budget Spike Activation Chance** *float*  
Only used when *Budget Spike Mode* is set to *Random*.  
This is the percentage chance of the budget spike feature activating.

- *public* **Budget Spike Interval** *int*  
Only used when *Budget Spike Mode* is set to *Interval* or *Interval_Random*.  
Determines how many times *Activate()* needs to be called before budget spike feature is activated.

- *public* **Budget Spike Interval Min** *int*  
Only used when *Budget Spike Mode* is set to *Interval_Random*.  
Determines the minimum number *Budget Spike Interval* can be set to after the budget spike feature activated.

- *public* **Budget Spike Interval Max** *int*  
Only used when *Budget Spike Mode* is set to *Interval_Random*.  
Determines the maximum number *Budget Spike Interval* can be set to after the budget spike feature activated.

### Save Behaviour Settings
These are properties that form the save behaviour feature.  
Enabling this feature allows the behaviour to save a part of the budget for an activation and use it at the next activation.

- *public* **Save Mode** *enum*  
Determines how the save feature is activated. Has the following options:
    - None: save feature will never be activated.
    - Random: save feature will randomly be activated.
    - Interval: save feature will be activated once per set interval.
    - Interval_Random: similar to 'Interval', but interval time is randomly picked.

- *public* **Min Save Percent** *float*  
Determines the minimum percent of budget to be saved for next time when save feature is activated.

- *public* **Max Save Percent** *float*  
Determines the maximum percent of budget to be saved for next time when save feature is activated.

- *public* **Save Chance** *float*  
Only used when *Save Mode* is set to *Random*.  
Determines the chance for the save behaviour to activate, in percentage.

- *public* **Save Interval** *int*  
Only used when *Save Mode* is set to *Interval*.  
Determines how many times *Activate()* needs to be called before save feature is activated.

- *public* **Min Rand Interval** *int*  
Only used when *Save Mode* is set to *Interval_Random*.  
Determines the minimum value the interval can be (inclusive).

- *public* **Max Rand Interval** *int*  
Only used when *Save Mode* is set to *Interval_Random*.  
Determines the maximum value the interval can be (inclusive).

### Options Settings
These form the "output" of the behaviour.

- *private* **Options** *List\<Option\>*  
The list of options that the behaviour can 'purchase' from.  
Other scripts cannot interface with this list, use the *AddOption* and *RemoveOption* functions instead.

## Editor Properties
The following features are to speed up development and don't influence the functionality of the behaviour in any way.

- *public* **Cycles To Simulate** *int*  
Determines the amount of *Ativate* call that will be simulated for the preview.

- **Preview Curve** *AnimationCurve*  
Shows a preview of a single instance simulation of the behaviour.

- **Recalculate Preview** *Inspector button*  
Regenerates the *Preview Curve*. This may change the result based on changed settings, or a random element.

## Public Methods

- **Activate**(previewMode *bool*)  
Activates a single iteration of the behaviour. Can be broken down to 3 steps:
    1. 'Purchase' options using budget.
    2. Gain new budget.
    3. Activate save feature (if applicable).
After these steps, the behviour repeats these steps depending on its settings.  
*previewMode* is set to *False* by default. When set to *True*, no options will activated and behaviour will not repeat.
    
- **Stop**()  
Stops the behaviour if *Activate Mode* is set to *Interval*. Use *Activate* to resume.
    
- **AddOption**(option *Option*)  
Adds an option to the *Options* list.

- **RemoveOption**(option *Option*) returns *bool*  
Attempts to remove an option from the *Options* list.  
Returns *true* is a matching option was found and removed.  
Returns *false* if no matching option was found.

- **ResetVars**()  
Used to reset internal counters and other variables.

## Data Types
### Option
[[/Img/Behaviours/World_Behaviours/OptionInspector.PNG]]  

The Option class holds information related to a specific option that the behaviour may "purchase".
Each *Option* has the following properties:

- *public* **Name** *string*  
The name of the option, only used for organizational purposes.

- *public* **Price** *int*  
The amount of budget it costs for the behaviour to 'purchase' this option.

- *public* **On Select** *UnityEvent*  
The event that is invoked when the option is 'purchased'.
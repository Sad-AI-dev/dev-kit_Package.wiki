*class in: [Utils](utils) /*
 *implements: [IList](https://learn.microsoft.com/en-us/dotnet/api/system.collections.ilist?view=net-7.0)*

# Weighted Chance
A class for handling weighted random chances.  

[[/Img/Utils/WeightedChanceInspector.PNG]]  
*The above image shows a WeightedChance of Type string as a variable called 'logs'.*  
*The WeightedChance may look significantly different based on the set types.*

## Properties

- *private* **Options** *List\<WeightedOption\>*  
The list containing all the options the class may choose from.

- *public* **Count** *int*  
The amount of options in the chances list. Cannot be set.

- *public* **IsReadOnly** *bool*  
Always returns *False*.  
This property is part of the *IList* interface.

## Public Methods

- **GetRandomEntry**() returns *T*  
Returns random entry from *chances* using weighted chance.  
Retrun type is determined by class.  
Example code:
```cs
public class MyClass {

    public WeightedChance<string> chances;
    
    //function is externally called by, for example, a UnityEvent
    public void ChooseOption() {
        Debug.Log(chances.GetRandomEntry()); //gets a random entry and logs result
    }
}
```

- **SetChance**(index *int*, newChance *float*(optional))  
Set the chance of an option at the *index* given.  
*NewChance* is set to 1 by defualt and cannot be set below 0.  
When *NewChance* is set below 0, it will be set to 0.

### IList Methods
The following methods are implemented as part of the *IList* interface.

- **IndexOf**(option *T*) returns *int*  
Returns the index of the *WeightedOption* with *option* in the *options* list.  
Returns -1 if no *WeightedOption* with *option* is found.

- **Insert**(index *int*, option *T*, chance *float*(optional))  
Interts a new *WeightedOption* into the *options* list at *index*.  
The new *WeightedOption* will have *option* and *chance* as data.  
If *chance* is not set, it is set to 1.  
If *chance* is set to lower than 0, *chance* will be set to 0.

- **RemoveAt**(index *int*)  
Removes the entry at *index* from the *options* list.

- **Add**(option *T*, chance *float*(optional))  
Adds a new *WeightedOption* to the end of the *options* list.  
The new *WeightedOption* will have *option* and *chance* as data.  
If *chance* is not set, *chance* will be set to 1;  
If *chance* is set to lower than 0, *chance* will be set to 0.

- **Clear**  
Clears the *options* list.

- **Contains**(option *T*) returns *bool*  
Returns *True* if the *options* list contains a *WeightedOption* with *option*.  
Returns *False* if not.

- **CopyTo**(array *T[]*, startIndex *int*)  
Clears the *array* and fills it with *option* from each *WeightedOption* in the *options* list.  
The *options* list is copied starting at the *startIndex*.

- **Remove**(option *T*) returns *bool*  
Returns *True* if the *options* list contains a *WeightedOption* with *option* and removes the entry.  
Returns *False* if not.

- **GetEnumerator**() returns *IEnumerator\<T\>*  
Returns the internal enumerator.

## Data Types
### Weighted Option
[[/Img/Utils/WeightedOptionInspector.PNG]]  

Each option in weighted chance has the following features:  

- **option** *T*  
The option to be returned when entry is chosen.

- **chance** *float*  
The comparative chance of option being chosen.  
Example: entry 1 with chance = 3, and entry 2 with chance = 1. In this example, entry 1 would have a 75% chance of being chosen and entry 2 would have a 25% chance.
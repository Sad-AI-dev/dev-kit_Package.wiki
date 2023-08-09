*class in: [Utils](utils) /*
 *implements: [IDictionary\<TKey, TValue\>](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.idictionary-2?view=net-7.0)*

# Unity Dictionary
A class that integrates the Dictionary class into the unity editor.  
The class can be directly interfaced with, following the same patterns as the c# Dictionary class.  
Some examples are:  
```cs
UnityDictionary<string, int> myUnityDict;
//loop over dict
foreach (KeyValuePair<string, int> pair in myUnityDict) {
    //execute code per pair here
}

//get specific index
int value = myUnityDict["myKey"];
```

[[/Img/Utils/UnityDictionaryInspector.PNG]]  
*The above image shows a UntiyDictionary of Type int and string as a variable called 'names'.*  
*The UnityDictionary may look significantly different based on the set types.*

## Properties

- *private* **Dictionary** *List\<Pair\>*  
This list is shown in the inspector. It's values are internally converted to a dictionary.

- *public* **Count** *int*  
Returns the amount of entries currently in the dictionary. Cannot be set.

- *public* **Keys** *ICollection\<Key\>*  
Returns the internal key collection. Cannot be set.

- *public* **Values** *ICollection\<Value\>*  
Returns the internal value collection. Cannot be set.

- *public* **IsReadOnly** *bool*  
Returns *False*. Cannot be set.

## Public Methods

- **Add**(key *Key*, value *TValue*)  
**Add**(pair *KeyValuePair\<Key, Value\>*)  
Adds an entry to the dictionary.

- **Remove**(key *Key*) returns *bool*  
**Remove**(pair *KeyValuePair\<Key, Value\>*) returns *bool*  
Removes the entry with the key that matches *key*.  
Returns *True* is the key was succesfully removed, *False* if not.

- **Clear**()  
Clears all entries within the dictionary.

- **ContainsKey**(key *Key*) returns *bool*  
Returns if the *key* is in the dictionary.

- **ContainsValue**(value *Value*) returns *bool*  
Returns if the *value* is in the dictionary.

- **TryGetValue**(key *Key*, out value *Value*) returns *bool*  
Sets *value* to the value matching *key* if the dictionary contains *key*.  
Returns *True* if the dictionary contains *key*.  
Returns *False* if not.

- **CopyTo**(pairs *KeyValuePair\<Key, Value\>[]*, startIndex *int*)  
Clears the *pairs* array and fills it with contents from the internal dictionary.  
The contents of the dictionary is copied starting at the *startIndex*.

- **GetEnumerator**() returns *IEnumerator\<KeyValuePair\<Key, Value\>\>*  
Returns the internal *IEnumerator*. Used to create foreach loop compatibility.
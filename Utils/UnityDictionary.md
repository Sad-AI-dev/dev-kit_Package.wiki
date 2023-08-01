*class in: [Utils](utils)*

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

- *public* **Keys** *KeyCollection*  
Returns the internal key collection. Cannot be set.

- *public* **Values** *ValueCollection*  
Returns the internal value collection. Cannot be set.

## Public Methods

- **GetEnumerator**() returns *IEnumerator*  
Returns the internal *IEnumerator*. Used to create foreach loop compatibility.

- **ContainsKey**(key *TKey*) returns *bool*  
Returns if the *key* is in the dictionary.

- **ContainsValue**(value *TValue*) returns *bool*  
Returns if the *value* is in the dictionary.

- **Add**(key *TKey*, value *TValue*)  
Adds an entry to the dictionary.

- **Remove**(key *TKey*)  
Removes the entry with the key that matches *key*.

- **Clear**()  
Clears all entries within the dictionary.
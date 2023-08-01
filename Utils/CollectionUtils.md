*class in: [Utils](utils)*

# Collection Utils
A class with some utlity functions for collections.  

## Public Methods

- **GetKeyFromValue**(dictionary *Dictionary\<Key, Value\>*, value *Value*) returns *Key*  
Searched the dictionary for a key that has a mathing *value*, returns *Key* if one is found, else returns default.

- **GetRandomEntry**(list *IList\<T\>*) returns *T*  
**GetRandomEntry**(array *T\[\]*) returns *T*  
**GetRandomEntry**(dictionary *Dictionary\<Key, Value\>*) returns *KeyValuePair\<Key, Value\>*  
Returns a random entry of a collection.

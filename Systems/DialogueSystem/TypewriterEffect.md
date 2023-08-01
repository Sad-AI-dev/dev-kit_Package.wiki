*class in: [Dialogue System](dialogueSystem) /*
 *Inherits from: [MonoBehaviour](https://docs.unity3d.com/ScriptReference/MonoBehaviour.html)*

# Typewriter Effect
The typewriter effect script handles the display effect, which displays each character in order, for the dialogue text.  

[[/Img/Systems/DialogueSystem/TypewriterEffectInspector.PNG]]

## Properties

- *private* **Delay** *float*  
The delay in seconds between each character being displayed.

- *private* **Punctuations** *List\<Punctuation\>*  
The punctuations list controls additionals delays for specific characters.

## Data Types
### Punctuation
[[/Img/Systems/DialogueSystem/PunctuationInspector.PNG]]  

Stores the data for additional delays for a specific character.
It has the following properties:  

- *public* **Punctuations** *List\<char\>*  
Holds the characters that should trigger the additional delay.

- *public* **Wait Time** *float*  
The additional time that should be waited when the punctuation is encountered.
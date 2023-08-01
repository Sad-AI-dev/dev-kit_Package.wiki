*class in: [Dialogue System](dialogueSystem) /*
 *Inherits from: [Scriptable Object](https://docs.unity3d.com/ScriptReference/ScriptableObject.html)*

# Dialogue Data
Dialogue Data is a scriptable object script that is the main method of creating content for the dialogue system.  

[[/Img/Systems/DialogueSystem/DialogueDataInspector.PNG]]

## Properties

- *private* **Dialogue** *List\<DialogueMessage\>*  
Holds the content of a dialogue.
    
- *private* **Responses** *List\<[Response](response)\>*  
Holds the responses for this dialogue. If left empty, dialogue will end after last text.

## Data Types
### DialogueMessage
[[/Img/Systems/DialogueSystem/DialogueMessageInspector.PNG]]  

Contains information about a dialogue, has the following properties:

- **Speaker** *string*  
Dictates what is filled into the *speaker* field.

- **Dialogue** *string*  
Dictates what is filled into the *dialogue* field.

- **Unskippable** *bool*  
Dictates if the dialogue is allowed to be skipped.
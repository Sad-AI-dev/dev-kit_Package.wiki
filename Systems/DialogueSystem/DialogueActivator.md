*class in: [Dialogue System](dialogueSystem) /*
 *Inherits from: [MonoBehaviour](https://docs.unity3d.com/ScriptReference/MonoBehaviour.html)*

# Dialogue Activator
The Dialogue Activator is used for starting a dialogue sequence.  

[[/Img/Systems/DialogueSystem/DialogueActivatorInspector.PNG]]

## Properties

- *private* **Data** *DialogueData*  
When *StartDialogue* is Invoked, this dialogue data will be used as a starting point for the dialogue.

## Public Methods

- **StartDialogue**(targetUI *DialogueUI*)  
Used to start a dialogue. Takes the target dialogueUI as a paramter.

- **SetDialogueData**(data *DialogueData*)  
Used to change which dialogue is activated when *StartDialogue* is called.
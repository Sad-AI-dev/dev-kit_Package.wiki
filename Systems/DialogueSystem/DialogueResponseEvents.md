*class in: [Dialogue System](dialogueSystem) /*
 *Inherits from: [MonoBehaviour](https://docs.unity3d.com/ScriptReference/MonoBehaviour.html)*

# Dialogue Response Events
The dialogue response events script allows for triggering unity events based on the response chosen in a dialogue.  

[[/Img/Systems/DialogueSystem/DialogueResponseEventsInspector.PNG]]

## Properties

- *public* **Event Links** *List\<ResponseLink\>*
Holds events for every Dialogue Data added in the list.  

## Data Types
### Response Link
[[/Img/Systems/DialogueSystem/ResponselinkInspector.PNG]]  

Links a piece of dialogue with a Unity event.
It has the following properties:

- *public* **Data** *[Dialogue Data](dialogueData)*  
A reference of the dialogue to detect responses on and link events to.
- *public* **Response Events** *List\<[ResponseEvent](responseEvent)\>*  
A list of Unity Events, automatically linked to the responses from the Dialogue Data.

- **Refresh** *Inspector Button*  
Force syncs the unity events in the response events list with the dialogue data.
*class in: [Interaction System](interactionSystem) /*
 *Inherits from: [MonoBehaviour](https://docs.unity3d.com/ScriptReference/MonoBehaviour.html)*

# Interactor
The interactor script can be attached to the object in order to allow it to interact.  

[[/Img/Systems/InteractionSystem/InteractorInspector.PNG]]

## Properties

- *public* **On Can Interact** *UnityEvent*  
Event is Invoked when the interactor encounters an interactable and no other interactables are in range.

- *public* **On Stop Can Intreact** *UnityEvent*  
Event is Invoked when the interactor moves out of range from an interactable and no other interactables are in range.

## Public Methods

-**TryInteract**()  
Used to interact with a nearby *[Interactable](interactable)*.
*class in: [Interaction System](interactionSystem) /*
 *Inherits from: [MonoBehaviour](https://docs.unity3d.com/ScriptReference/MonoBehaviour.html)*

# Interactable
The Interactable script can be attached to an object to allow it to be interacted with. 
If the interactable needs the be destroyed, use the *DestroyInteractable* function. 
In order to function, the interactable needs a trigger collider to detect interactors.  

[[/Img/Systems/InteractionSystem/InteractableInspector.PNG]]

## Properties

- *public* **On Interact** *UnityEvent\<[Interactor](interactor)\>*  
Identical to On Interact Void, but passes the interactor that interacted with the object as a parameter.
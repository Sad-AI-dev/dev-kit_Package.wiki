*class in: [Behaviours](behaviours) /*
 *Inherits from: [MonoBehaviour](https://docs.unity3d.com/ScriptReference/MonoBehaviour.html)*

# Texture Scroller
The Texture Scroller is a behaviour that scrolls and loops a UI image.  
For the best result, set the sprite's *Wrap Mode* to *Repeat* in its import settings.  

[[/Img/Behaviours/UI_Behaviours/TextureScrollerInspector.PNG]]

## Properties

- *public* **Scroll Speed** *float*  
Determines the speed the image is scrolled at.

- *public* **Scroll Direction** *Vector2*  
Determines which direction the image is scrolled in.  
This value is normalized.
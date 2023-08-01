*class in: [Health Manager System](healthManagerSystem) /*
 *Inherits from: [Health Bar](healthBar)*

# Transform Health Bar
Inherits from the Health Bar class. Displays health by scaling a Transform.  

[[/Img/Systems/HealthSystem/TransformHealthBarInspector.PNG]]

## Properties

- *public* **Target Transform** *Transform*  
Transform to be scaled.  
If left empty, current transform will be used.

- *private* **scaleX** *bool*  
If set to *true*, scales the *targetTransform* over the x-axis.

- *private* **scaleY** *bool*  
If set to *true*, scales the *targetTransform* over the Y-axis.

- *private* **scaleZ** *bool*  
If set to *true*, scales the *targetTransform* over the Z-axis.

## Public Methods

**UpdateHealthBar**(percentage *float*)  
An abstract function to be overwritten.  
*percentage* is a number between 1 and 0, where 1 is full health and 0 is death.
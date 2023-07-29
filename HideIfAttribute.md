*class in: [Utils](utils) /*
 *Inherits from: [PropertyAttribute](https://docs.unity3d.com/ScriptReference/PropertyAttribute.html)*

# Hide If Attribute
The Hide If Attribute is an attribute that can hide fields in the editor based on a conditional field.  
The Attribute takes a *string* as an argument, which refers to the conditional field.  
It is highly recommended to use *nameof* with this attribute, in order to keep code maintainable.  
It supports *bool* fields, as well as *bool* lambda expressions.  
Examples of how to use this attribute can be seen below.  

```cs
public class MyClass : MonoBehaviour {
	public bool hideField;
	[HideIf(nameof(hideField))]
	public int hideableField;
}
```
In the above example, when the field *hideField* is set to *True* in the editor, the field *hideableField* will be hidden.  

```cs
public class MyClass : MonoBehaviour {
	public bool foo;
	[HideIf(nameof(hideField))]
	public int hideableField;

	public bool hideField => foo;
}
```
The above example shows how to use lambda expressions with the Hide If Attribute.  
This can be used to create more complex conditional statements.  
For example, this can be used to read an enum value, as shown below.  

```cs
public class MyClass : MonoBehaviour {
	public enum MyEnum {
		show,
		hide
	}

	public MyEnum hideState;
	[HideIf(nameof(isHidden))]
	public int hideableField;

	public bool isHidden => hideState == MyEnum.hide;
}
```

## Developer Notes
There are a few unintented interactions that may occur when using the Hide If Attribute.  
One of the known examples is when the attribute is used on a collection field, such as an *Array* or *List*.  
Elements within a collection field should behave as expected, with the exception of collection fields, as mentioned above.
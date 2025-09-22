# Intro
The UIGenerator uses custom metadata attributes for properties and classes in order to generate controls for the related objects.

_In the upcoming future, support for methods attributes will be added as well._

This documentation refers to all the custom metadata created and should offer proper examples on how to use them. There are 3 main chapters splitting the attributes regarding their respective use namely **classes**, **properties**, **methods**.

# Class Attributes

## Include System
Used for automatically generating more complex menus with the UIGenerator. This attribute works together with an interface (`IObjectSystem`) and a UserControl (`SystemsPanel`) to generate the UI at runtime. `IObjectSystem` contains a property called "`Name`" which needs to be set in inheriting classes for the title of the card.

<u>**_Dependencies_**</u>

It is depending on **1 enumeration** and also offers the possibility of ordering the specific sub menus through a byte field. The enumeration is called `SystemClasses` and represents the main menus in which the the runtime UI should be generated. _**It cannot be inherited**_.

`SystemClasses `contains 4 entries for now, but only 3 are used to stack generated UI. _If a new menu is required, this enum needs a new entry as well_.

`enum SystemClasses`
 `{
     None,
     Space3D,
     Machine,
     Settings
 };`


<u>**_Header Usage_**</u>

Since the attribute has 2 constructors it also has 2 working header formats.

*  **[IncludeSystem(SystemClasses)]**  
    
    This will generate UI based on all the properties of this class and will add the related controls to the SystemPanel usercontrol which matches the SystemClasses reference.  
    
    Example:    
    `[IncludeSystem(SystemClasses.Space3D)]`    
    `public class AxisConfigurationSystem : IObjectSystem, IStateController`    
    Adds an instance of AxisConfigurationSystem (used like a singleton) to the usercontrol that represents Space3D settings.

* **[IncludeSystem(SystemClasses, byte)]**    
    
    Works like before but also arranges the generated UI based on the Byte parameter. The counting starts from 0. Systems without a byte parameter would usually be placed last.  

    Example:  
    `[IncludeSystem(SystemClasses.Settings, 1)]`    
    `public class InputConfigurationSystem : IObjectSystem`  
    Besides adding the generated UI to Settings SystemControl, it also sets it as the second card to be displayed.

<div align="center">
 <img width="406" height="286" alt="image" src="https://github.com/user-attachments/assets/acd21656-52ab-4426-8db4-c9bd40b4fe8b" />
</div>  

# Properties Attributes

## Range

Used for numerical properties (int, float, double, etc.).  
The UIGenerator will create a stylized slider for the property with this attribute.  
It does not have custom dependecies but it has a series of parameters.  

<u>_**Parameters**_</u>

This attribute can work with 5 parameters from which only 2 are mandatory(min, max).
* Min - sets the minimum to which the slider may go (int)
* Max - sets the maximum to which the slider may go (int)
* Tick - sets the slider indenting, how much a step means either up or down (float)
* ShowText - controls if text is displayed over the thumb of the slider (boolean)
* Content - sets the custom text next to the value over the thumb (string)

<u>**_Header Usage_**</u>

* **[Range(int, int)]**  
  Creates a simple slider which goes from min to max with tick = 1 and displaying the value above the thumb.

  Example:  
  `[Range(1, 25)]`  
  `public float Thickness { ... }`

* **[Range(int, int, bool)]**  
  Creates a simple slider which goes from min to max with tick = 1 and it can hide the text above the thumb.  
  False = text hidden, True = text displayed

  Example:  
  `[Range(1, 25, false)]`  
  `public float Thickness { ... }` 

* **[Range(int, int, string)]**  
  Allows addition of special characters or strings to the text above the thumb.  
  Sets the content value.

* **[Range(int, int, float)]**  
  Allows setting a custom indent value through float which dictates how much / scroll the slider will go up or down.  
  Sets the tick value.

* **[Range(int, int, float, string)]**  
  Allows setting both the tick and content value through the float and string parsed.

* **[Range(int, int, float, bool)]**  
  Allows setting both the tick and the showText value through the float and bool parsed.

* **[Range(int, int, string, bool)]**  
  Allows setting both the content and the showText value through the string and bool parsed.

* **[Range(int, int, float, string, bool)]**  
  Sets all the properties of the slider offering the most customizable option of the header. Text can be altered, shown or hidden and the indent can be modified to a custom value.

<div align="center">
   <img width="379" height="58" alt="image" src="https://github.com/user-attachments/assets/5622165f-d990-4e05-ad68-94ff2cef2c2f" />
</div>

<br></br>
## Hide In Production  

Used for any kind of property.  
UIGenerator will ignore properties with this attribute avoiding creating UI elements for them if the solution is ran on Release instead of Debug.  
It has no dependencies and no parameters.  

<u>**_Header Usage_**</u>  
  
  Example:  
  **[HideInProduction]** public Guid ID => _id;

<br></br>
## EnumUIOptions [**DEPRECATED**]

   Previously used for generating a dropdown menu from flag enum properties. It had the feature of single or multiple selection for the flags and it had 1 custom dependency (`enum EnumOptions`).  
  Currently it has been replaced with another attribute.

<br></br>
## Selectable Enum

  Used for enums, more specifically flags.  
  Creates a dropdown menu based on the elements of the enum type. Previously known as `EnumUIOptions`.  
  It has one custom dependency: `enum SelectionOptions`.

<u>**_Dependencies_**</u>  

  SelectionOptions determines how the user will interact with the control being able to either select one or multiple items from the enum.  
  `enum SelectionOptions { Default, SingleSelection, MultipleSelection, }`

<u>**_Parameters_**</u>  

  No mandatory parameters.  
* Options - single or multiple select (SelectionOptions enum)

<u>**_Header Usage_**</u>  
* **[SelectableEnum]**
* **[SelectableEnum(SelectionOptions)]**  

  Example:  
  `[SelectableEnum(SelectionOptions.MultipleSelection)]`  
  `public ColorEnumExample Colors { ... }`  

  `[Flags]`
  `public enum ColorEnumExample { Gray = 0x0001, Red = 0x0010, Blue = 0x0100, Cyan = 0x1000, Brown = 0x00010000, Magenta = 0x00100000 }`

<div align="center">
  <img width="453" height="193" alt="image" src="https://github.com/user-attachments/assets/d09c06b4-04fb-494d-a36c-31b3e8423adc" />
</div>


<br></br>
## Selected Item  

  Used for almost any type of property in relationship with a list/collection of that designated type.  
  Links a property of a designated type to a list/collection property of the same type. Builds a dropdown menu from that list/collection and lets the user pick a selected item which will then be set as the value of the SelectedItem property.  
  By best practices make the list/collection property either `[Browsable(false)]` or `[HideInProduction]` to avoid making a UI control for it as well.
  It has no custom dependency but it takes one parameter.  

<u>**_Parameters_**</u>  

  Has one parameter and it is mandatory.  
  * CollectionPropertyName - the name of the list or collection property from the same object (string)

<u>**_Header Usage_**</u>  

* **[SelectedItem(string)]**  
  
  Example:  
  `[SelectedItem("TestList")]`  
  `public string SelectedTest { get; set; }`  

  `[Browsable(false)]`  
  `public List<string> TestList { get; } = new List<string>() { "Test1", "Test2", "Test3" };`  

<div align="center">
  <img width="370" height="127" alt="image" src="https://github.com/user-attachments/assets/b05fdc47-c29a-490b-b90c-0ddb6bb78376" />
</div>

# Methods Attributes

_Coming soon..._
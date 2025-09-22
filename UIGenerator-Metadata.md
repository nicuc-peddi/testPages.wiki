# Intro
The UIGenerator uses custom metadata attributes for properties and classes in order to generate controls for the related objects.

_In the upcoming future, support for methods attributes will be added as well._

This documentation refers to all the custom metadata created and should offer proper examples on how to use them. There are 2 (3) main chapters splitting the attributes regarding their respective use namely **classes**, **properties**. (methods.)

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
# Intro
The UIGenerator uses custom metadata attributes for properties and classes in order to generate controls for the related objects.

_In the upcoming future, support for methods attributes will be added as well._

This documentation refers to all the custom metadata created and should offer proper examples on how to use them. There are 2 (3) main chapters splitting the attributes regarding their respective use namely **classes**, **properties**. (methods.)

# Class Attributes

## Include System
Used for automatically generating more complex menus with the UIGenerator. This attribute works together with an interface (`IObjectSystem`) and a UserControl (`SystemsPanel`) to generate the UI at runtime. 

### Dependencies

It is depending on **1 enumeration** and also offers the possibility of ordering the specific sub menus through an int field.
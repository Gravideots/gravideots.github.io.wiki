EventsCollectionCreator is an a editor extension, that will help you create event collection before you start your game. 

It's also have a partial keyword that give you a possibility to extend current class and create your own realization.
```csharp
    public partial class EventsCollectionCreator : EditorWindow
```
### Partial Methods

* CreateNewEvent is method for creating new event. 
 
```csharp
    partial void CreateNewEvent();
```
* ShowPrefeences is method to draw Object fields, collection name, and button "Create new collection".
```csharp
    partial void ShowPrefeences();
```
* ShowCalendar is method to draw calendar and controlls to set info to new event.
```csharp
    partial void ShowCalendar();
```
* ShowEvents is method to show all created event and possibility to delete it.
```csharp
    partial void ShowEvents();
```
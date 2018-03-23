CEvent is a solution for handling events through the object instances directly. Every class that derive from EventDispatcher is basically able to add, remove and dispatch events.

This event system can be used in a local and global way. In other words, every events are local by default, you must have a reference to a EventDispatcher to add, remove or dispatch an event on that specific instance but you can also use a singleton EventDispatcher to act like a global event handler. If you don't want to use singletons, you still can get a global behaviour by having a specific object that would act like the global event handler but you would have to inject that reference manually when needed.

Here are the scripts that you can use:

#### EventDispatcher.cs:
Derive from this script any non-monobehaviour class that should act like an event dispatcher.

#### MBEventDispatcher.cs:
Exactly like the previous one but for the monobehaviour classes.

#### GlobalCEvent.cs:
The singleton event dispatcher.

#### ICEventArgs.cs:
Interface that must be implemented for any data class that should be sent through an event.

![](https://i.imgur.com/OYT5Kv1.jpg)

For more information check out the event demo ([example script](https://github.com/Robray/RUTools/blob/master/Assets/RUTools/Demo/Tools/Event/EventsExample1.cs)).
There are 2 implementations of the famous singleton pattern for Unity.

#### Singleton.cs:
This script can be used for any non-monobehaviour class. You just have to derive from it and your class becomes a persistent singleton.

#### MBSingleton.cs:
This one is only for the monobehaviour classes. It works exactly like the previous one except that the singleton is not persistent by default. Meaning that if you change scenes, the singleton object will be destroyed and a new one will be created once you call it.

I made 2 versions of a fps display script.

#### FPSDisplay.cs:
This script uses the Unity OnGUI callback resulting in a small garbage generation every call. But it doesn't need anything else to work, just drag and drop it on an object.

![](https://i.imgur.com/Dx63dqC.jpg)

#### FPSDisplayUIText.cs:
This is the GC free version. It uses a Text component to display the fps count, so you have to drag and drop this one on an object with a Text component attached.
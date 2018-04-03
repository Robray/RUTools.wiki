Here is a simple implementation of a localization solution. With this tool you will be able to change texts, sounds and textures in one function call to update everything to the given language. I chose to work with string ids for identifying every asset but you can make your own localization controller to handle any type of id you want.

#### LocalizationControllerByStringID.cs:
This is the controller class. It is responsible for updating the language and storing all the associated data.

#### LocalizationControllerByStringIDAsset.cs:
I also wanted to make a ScriptableObject solution for this tool, so if you don't want to declare the object inside you own script or you just want to make the controller into a reusable asset, use this implementation.

#### LocAgentByStringID.cs:
A localization agent is a component attached to an object that needs to be modified when the language is updated. This agent must at one point get a reference to a localization controller in order to add itself to the callback list (or the other way around). There are a lot of ways to do this. I kept things very basic, so the LocAgentByStringID only holds an ID and everything else must be added manually. Check out the demo for a custom localization agent example.


![](https://i.imgur.com/cXdE0qm.jpg)

For more information check out the event demo ([example script](https://github.com/Robray/RUTools/blob/master/Assets/RUTools/Demo/Tools/Localization/LocAgentExample1.cs)).

The target action system can be used to call an action on a list of entities which are inside the defined trigger zone. 

For example: it could be used for a fireball that should hit every enemy on its way until it explodes or even for a simple punch where there would be a trigger collider on the fist and if something enters that trigger while the action is active, it would be affected by the action.



#### TargetAction.cs:
This script is used as a component and needs a [TargetCollector](https://github.com/Robray/RUTools/wiki/Collision-Collector) to work. It can be configured to a lot of different situations, you can change the lifetime, the number of times that a target can be affected, the looped callback interval and more.

<p align="center">
  <img src="https://user-images.githubusercontent.com/8873667/37920559-7d500f86-3127-11e8-9723-b696237d154f.gif">
</p>

For more information check out the target action demo ([example script](https://github.com/Robray/RUTools/blob/master/Assets/RUTools/Demo/Systems/Action/TargetAction/TargetActionExample1.cs)).
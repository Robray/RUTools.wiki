This system's goal is to synchronize multiple effects and to make the whole thing reusable. It can be used in situations where you need to launch a lot of independent effects and you would like the ability to stop and replay them whenever you want. The system is meant to be used independently from any type of entity, for instance:

Imagine having a HitFX system that contains particle effects, blood decals appearing on the ground, and some other custom effects. The system can be pooled and when an entity is hit, you can take this HitFX from the pool and place it where you need. When the system ends, it will automatically go back in the pool.

#### FXController.cs:
The main controller script. This is the component that can be pooled and reused. It has different types of ending (Nothing, Disable, Destroy or Dispose).

#### FXBase.cs:
Any new custom effects must derive from FXBase. It has a few callbacks that can be overridden to handle the start and end of this specific effect.

<p align="center">
  <img src="https://user-images.githubusercontent.com/8873667/38044150-3948dfbe-32b9-11e8-8b7c-657f29afd372.gif">
</p>

For more information, check out the fx controller demo.
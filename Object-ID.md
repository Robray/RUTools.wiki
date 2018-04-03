Sometimes you might need to store an object with a custom id. After choosing the type of id you want, you have to find a solution for storing those ids. If you are using strings for example, you might store those variables inside a static utility script or something else. This is where the ObjectID alternative could be useful.

An ObjectID is an asset that needs to be created like a material and its only purpose is to store an ID, after that, is it up to you how you use it. The benefits of using this method is that you are decoupling the ids from the code making them reusable assets and if you need to modify an id, you only have to change it once inside the ObjectID asset and since every other script using this id are actually referencing the object instance, they are not affected in any way by the changes.

#### StringID.cs:
With this implementation you have to manually specify the string id inside the asset exposed field.

#### InstanceID.cs:
The instance id class is using the asset's instance id as the custom id. You might prefer this implementation if you don't need your ids to make sense in a human perspective.
Object pooling is a good way of reusing objects in order to avoid runtime instantiation. To use this tool, you have a choice between 2 different pools.

#### ObjectPool.cs:
This is the basic pool, it references only one type of object, it has a start size and a incremental size that specify how many items you want to instantiate once there is no more free items available.

#### MultiObjectPoolByStringID.cs:
The multi pool is just an extension of the previous class. It basically contains several ObjectPools sorted by string id. This allows you to have multiple different types of objects inside the same pool that you can retrieve by id.

#### MultiObjectPoolByStringIDAsset.cs:
The scriptable object version of the previous pool. You can use this one as an independant reusable asset but don't forget to clear the data if you don't want it to persist between scene.

#### AssetPool.cs:
This implementation of object pooling is a bit different. It is based on the [Object ID](https://github.com/Robray/RUTools/wiki/Object-ID) logic, it adds some levels of abstraction between the pool and the pooled assets. Here you don't reference the prefab directly into the pool, instead you create an asset that will reference the prefab and you link that asset into the pool. This asset can store a local id or even reference an external Object ID if you want to separate those 2.

#### MultiAssetPoolByStringID.cs:
Same concept of multi pool as before.

#### MultiAssetPoolByStringIDAsset.cs:
The scriptable object version of the previous pool.

In addition to those pools, there are also 2 other classes for the pooled items.

#### PoolableMBObject.cs:
Any object that needs to be poolable should derive from this class. It adds a small feature that allows to dispose of the object without the associated pool reference.

#### PoolableComponent.cs:
The poolable component is an alternative to the previous inheritance based solution. To use this one, you just have to add this component on the gameobject that must be pooled.

![](https://i.imgur.com/eQzeLIO.jpg)

For more information check out the pool demo ([example script](https://github.com/Robray/RUTools/blob/master/Assets/RUTools/Demo/Tools/Pool/PoolExample1.cs)).
Object pooling is a good way of reusing objects in order to avoid runtime instantiation. To use this tool, you have a choice between 2 different pools.

#### ObjectPool.cs:
This is the basic pool, it references only one type of object, it has a start size and a incremental size that specify how many items you want to instantiate once there is no more free items available.

#### MultiObjectPool.cs:
The multi pool is just an extension of the previous class. It basically contains several ObjectPools sorted by id. This allows you to have multiple different type of objects inside the same pool that you can retrieve by id.

In addition to those pools, there are also 2 other classes for the pooled items.

#### PoolableMBObject.cs:
Any object that needs to be poolable should derive from this class. It adds a small feature that allows to dispose of the object without the associated pool reference.

#### PoolableComponent.cs:
The poolable component is an alternative to the previous inheritance based solution. To use this one, you just have to add this component on the gameobject that must be pooled.

![](https://i.imgur.com/eQzeLIO.jpg)

For more information check out the pool demo ([example script](https://github.com/Robray/RUTools/blob/master/Assets/RUTools/Demo/Tools/Pool/PoolExample1.cs)).
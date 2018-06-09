### How to get object from pool

```cs
using TP; // namespace required to have access to TPObjectPool

// Returns first deactivated GameObject in given pool
// if createNew is true AND there is no free object it'll create and return new object
TPObjectPool.GetFreeObject(string poolName, bool createNew);

// Returns first activated GameObject in given pool
TPObjectPool.GetBusyObject(string poolName);

// Returns List of all GameObjects in given pool
TPObjectPool.GetObjects(string poolName);

// Returns List of all free GameObjects in given pool
TPObjectPool.GetFreeObjects(string poolName);

// Returns List of all activated GameObjects in given pool
TPObjectPool.GetBusyObjects(string poolName);

// Returns length of free objects in given pool
TPObjectPool.FreeObjectsLength(string poolName);

// Returns length of busy objects in given pool
TPObjectPool.BusyObjectsLength(string poolName);

// Returns length of all objects in given pool
TPObjectPool.ObjectsLength(string poolName)
```
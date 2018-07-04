```cs
using TP; // namespace required to have access to TPObjectPool

// Creates pool with its unique key with pool objects
// capacity -> Additional capacity to stack (final is capacity + objects length)
TPObjectPool.CreatePool(int poolKey, int capacity = 10, params GameObject[] poolObjects);

// Creates pool with its unique key with multiplied pool objects by length
// capacity -> Additional capacity to stack (final is capacity + objects length)
TPObjectPool.CreatePool(int poolKey, GameObject poolObject, int length, int capacity = 10)

// Put (doesn't instantiate) object to existing pool
TPObjectPool.PushObject(int poolKey, GameObject poolObject);

// Put (doesn't instantiate) object to existing pool
TPObjectPool.PushObjects(int poolKey, params GameObject[] poolObjects);
```

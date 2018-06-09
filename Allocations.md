### Before you'll use pooled object, you need to allocate them in memory. These functions will Instantiate your GameObjects (prefabs or not), deactive them and store in memory as well.

```cs
using TP; // namespace required to have access to TPObjectPool

// Creates or adds to existing pool with its unique key with GameObjects.
TPObjectPool.AddToPool(string poolName, params GameObject[] gameObjects);

// Creates or adds to existing pool with its unique key with GameObjects copies of given length.
TPObjectPool.AddToPool(string poolName, GameObject gameObject, int length);
```

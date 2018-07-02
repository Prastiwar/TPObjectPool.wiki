### How to get object from pool

```cs
using TP; // namespace required to have access to TPObjectPool

// Takes out (removes and returns objs from pool) array of objects in state from pool
TPObjectPool.PopObjects(int poolKey, TPObjectState state = TPObjectState.Auto);

// Takes out (removes and returns obj from pool) first object in state from pool
TPObjectPool.PopObject(int poolKey, TPObjectState state = TPObjectState.Auto);

// Returns (without removing from pool) object in state from pool
TPObjectPool.Peek(int poolKey, TPObjectState state = TPObjectState.Auto);

// Returns length of objects in given state in given pool
TPObjectPool.Length(int poolKey, TPObjectState state = TPObjectState.Auto);
```
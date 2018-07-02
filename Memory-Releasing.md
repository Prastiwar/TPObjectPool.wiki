### If you don't need pool anymore, you can dispose it and release some memory

```cs
using TP; // namespace required to have access to TPObjectPool

// Clears, Destroys every pool stored before, destroyObjects controls if objects should be destroyed too
TPObjectPool.Dispose(bool destroyObjects = true);
TPObjectPool.Dispose(int poolKey, bool destroyObjects = true);

// Clears pool from deactive (unused) objects
TPObjectPool.RemoveUnused(int poolKey, bool destroyObjects = true);
```
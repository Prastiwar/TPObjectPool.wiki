### If you don't need pool anymore, you can dispose it and release some memory

```cs
using TP; // namespace required to have access to TPObjectPool

// Clears, Destroys every pool stored before (with their GameObjects)
TPObjectPool.Dispose();

// Clears, Destroys given pool (with their GameObjects)
TPObjectPool.ClearPool(string poolName);
```
### If you'd like to check to be sure about something

```cs
using TP; // namespace required to have access to TPObjectPool

// Checks if there is pool with given key
TPObjectPool.HasKey(string poolName);

// Checks if there is any object in given pool
TPObjectPool.HasAnyObject(string poolName);

// Checks if there is any free object in given pool
TPObjectPool.HasAnyFreeObject(string poolName);

// Checks if there is any activated object in given pool
TPObjectPool.HasAnyBusyObject(string poolName);
```
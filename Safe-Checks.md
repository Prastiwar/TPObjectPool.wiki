### If you'd like to check to be sure about something

```cs
using TP; // namespace required to have access to TPObjectPool

// Checks if there is pool with given key
TPObjectPool.HasKey(int poolKey);

// Checks if there is any object in given state in given pool (State auto returns all objects)
TPObjectPool.HasAnyObject(int poolKey, TPObjectState state = TPObjectState.Auto);
```
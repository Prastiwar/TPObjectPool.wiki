### If you have stored objects in pool, you can use SetActive true/false instead of destroying/instantiating

```cs
using TP; // namespace required to have access to TPObjectPool

// Auto state toggles activation of deactive object if don't find, it'll toggle activation of active object

// Toggles activation of first found object with given state
TPObjectPool.ToggleActive(int poolKey,
             TPObjectState state = TPObjectState.Auto,
             bool createNew = false,
             Vector3? position = null, 
             Quaternion? rotation = null);

// Toggles activation of all found objects with given state
TPObjectPool.ToggleActiveAll(int poolKey,
                TPObjectState state = TPObjectState.Auto,
                Vector3? position = null,
                Quaternion? rotation = null);

// Toggles activation of first found object with given state after delay
TPObjectPool.ToggleActive(int poolKey,
                          float delay,
                          TPObjectState state = TPObjectState.Auto,
                          bool createNew = false,
                          Vector3? position = null,
                          Quaternion? rotation = null);

// Toggles activation of all found objects with given state after delay
TPObjectPool.ToggleActiveAll(int poolKey,
                             float delay,
                             TPObjectState state = TPObjectState.Auto,
                             Vector3? position = null,
                             Quaternion? rotation = null);
```
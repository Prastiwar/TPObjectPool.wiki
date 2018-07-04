### If you have stored objects in pool, you can use SetActive true/false instead of destroying/instantiating

```cs
using TP; // namespace required to have access to TPObjectPool

// Auto state toggles activation of deactive object if don't find, it'll toggle activation of active object

// pushObject -> Should push object to pool after toggle activation?
TPObjectPool.ToggleActive(int poolKey, GameObject poolObject, bool pushObject = false);
TPObjectPool.ToggleActive(int poolKey, GameObject poolObject, Vector3 position, Quaternion rotation, bool pushObject = false);
TPObjectPool.ToggleActive(int poolKey, GameObject poolObject, Vector3 position, bool pushObject = false);
TPObjectPool.ToggleActive(int poolKey, GameObject poolObject, Quaternion rotation, bool pushObject = false);

// Toggles active of first found object with given state
// state -> State of searched object to be toggled
// createNew -> Should create new object if none found?
TPObjectPool.ToggleActive(int poolKey, TPObjectState state, bool createNew = false);
TPObjectPool.ToggleActive(int poolKey, TPObjectState state, Vector3 position, Quaternion rotation, bool createNew = false);
TPObjectPool.ToggleActive(int poolKey, TPObjectState state, Vector3 position, bool createNew = false);
TPObjectPool.ToggleActive(int poolKey, TPObjectState state, Quaternion rotation, bool createNew = false);

// Toggles active all found objects of given state
TPObjectPool.ToggleActiveAll(int poolKey, TPObjectState state);
TPObjectPool.ToggleActiveAll(int poolKey, TPObjectState state, Vector3 position, Quaternion rotation);
TPObjectPool.ToggleActiveAll(int poolKey, TPObjectState state, Vector3 position);
TPObjectPool.ToggleActiveAll(int poolKey, TPObjectState state, Quaternion rotation);
```
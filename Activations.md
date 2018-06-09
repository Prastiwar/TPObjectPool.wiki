### If you have stored objects in pool, you can use SetActive true/false instead of destroying/instantiating

```cs
using TP; // namespace required to have access to TPObjectPool

// Sets object active lub deactive (value) and you can (but don't have to) set its position or rotation
TPObjectPool.SetActive(GameObject gameObject, bool value, Vector3 position = null, Quaternion rotation = null);

// Sets all objects in pool active lub deactive (value) and you can (but don't have to) set its position or rotation
TPObjectPool.SetActive(string poolName, bool value, Vector3 position = null, Quaternion rotation = null);
```

_**If you use scripting runtime version before 4.x, you'll need to use coroutine to delay function:**_
```cs
// Sets object active lub deactive (value) after delay and you can (but don't have to) set its position or rotation
TPObjectPool.SetActive(MonoBehaviour mono, GameObject gameObject, float delay, bool value, Vector3 position = null, Quaternion rotation = null)

// Sets all objects in pool active lub deactive (value) after delay and you can (but don't have to) set its position or rotation
TPObjectPool.SetActive(MonoBehaviour mono, string poolName, float delay, bool value, Vector3 position = null, Quaternion rotation = null);

// Sets object active lub deactive (value) after delay and you can (but don't have to) set its position or rotation
StartCoroutine(TPObjectPool.SetActive(GameObject gameObject, float delay, bool value, Vector3 position = null, Quaternion rotation = null));

// Sets all objects in pool active lub deactive (value) after delay and you can (but don't have to) set its position or rotation
StartCoroutine(TPObjectPool.SetActive(string poolName, float delay, bool value, Vector3 position = null, Quaternion rotation = null));
```

_**If you use scripting runtime version 4.x or newer, you'll can use asynchronous method to delay function:**_
```cs
// Sets object active lub deactive (value) after delay and you can (but don't have to) set its position or rotation
TPObjectPool.SetActive(GameObject gameObject, float delay, bool value, Vector3 position = null, Quaternion rotation = null);

// Sets all objects in pool active lub deactive (value) after delay and you can (but don't have to) set its position or rotation
TPObjectPool.SetActive(string poolName, float delay, bool value, Vector3 position = null, Quaternion rotation = null);
```
### Some extra actions to control GameObjects activation

```cs
public delegate void ActivationEventHandler(GameObject gameObject, bool value);

// This ActivationEventHandler delegate is called just before object from pool is set active/deactive.
TPObjectPool.OnBeforeActivation;

// This ActivationEventHandler delegate is called just after object from pool is set active/deactive.  
TPObjectPool.OnAfterActivation;
```

```cs
using TP;
using UnityEngine;

public class MyScript : MonoBehaviour
{
    const int MyPoolKey = 0;
    const int MyBulletsKey = 1;
    [SerializeField] private GameObject bulletPrefab; // drag your bullet prefab there from inspector
    [SerializeField] private GameObject[] gameObjectPrefabs; // drag your prefabs there from inspector
    [SerializeField] private Transform[] spawnPoints; // drag some positions there from inspector
    [SerializeField] private Transform firePoint; // drag there end point of barrel from your gun

    private void Awake()
    {
        TPObjectPool.AddToPool(MyPoolKey, gameObjectPrefabs); // pool with your gameObjectPrefabs
        TPObjectPool.AddToPool(MyBulletsKey, bulletPrefab, 10); // 10 bullets in one pool
        InvokeRepeating("SpawnObject", 1, 1); // active some object every second
    }

    private void Update()
    {
        // if player hits left mouse button -> shoot bullet
        if (Input.GetMouseButtonDown(0))
            Shoot();
    }

    private void Shoot()
    {
        Vector3 relativePos = firePoint.forward - firePoint.position;
        Quaternion rotation = Quaternion.LookRotation(relativePos); // look forward
        // Sets deactivated bullet active from firepoint, with look at given pos
        // (if there is no that object in pool - create new one)
        TPObjectPool.ToggleActive(MyBulletsKey, TPObjectState.Deactive, true, firePoint.position, rotation);
        TPObjectPool.Peek(MyBulletsKey, TPObjectState.Active).GetComponent<Rigidbody>().AddForce(Vector3.forward); // just shot
    }

    private void SpawnObject()
    {
        int randIndex = Random.Range(0, spawnPoints.Length); // Get random position from spawnpoints
        TPObjectPool.ToggleActive(MyPoolKey, TPObjectState.Deactive, true, spawnPoints[randIndex].position); // sets object active on random position
        TPObjectPool.ToggleActive(MyPoolKey, 5, TPObjectState.Active, false); // object'll be deactivated after 5 seconds.
    }
}
```
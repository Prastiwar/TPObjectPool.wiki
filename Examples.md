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
        TPObjectPool.CreatePool(MyPoolKey, 0, gameObjectPrefabs);
        TPObjectPool.CreatePool(MyBulletsKey, bulletPrefab, 100);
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
        var bullet = TPObjectPool.PopObject(MyBulletsKey, TPObjectState.Deactive, true);
        TPObjectPool.ToggleActive(MyBulletsKey, bullet, firePoint.position, rotation, false);
        bullet.GetComponent<Rigidbody>().AddForce(Vector3.forward); // just shot
        TPObjectPool.ToggleActive(MyBulletsKey, 1.5f, bullet, true); // after 1.5s bullet will deactive and push to pool again
    }

    private void SpawnObject()
    {
        int randIndex = Random.Range(0, spawnPoints.Length); // Get random position from spawnpoints
        TPObjectPool.ToggleActive(MyPoolKey, TPObjectState.Deactive, spawnPoints[randIndex].position, true); // sets object active on random position (create new if doesnt exist)
    }
}
```
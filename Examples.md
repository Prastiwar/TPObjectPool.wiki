```cs
using TP;
using UnityEngine;

public class MyScript : MonoBehaviour
{
    const string MyPoolKey = "MyPool"; // Safely use string as a key
    const string MyBulletsKey = "Bullets"; // Safely use string as a key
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
        GameObject bullet = TPObjectPool.GetFreeObject(MyBulletsKey, true); // get free or create new bullet
        Vector3 relativePos = firePoint.forward - firePoint.position;
        Quaternion rotation = Quaternion.LookRotation(relativePos); // look forward
        TPObjectPool.SetActive(bullet, true, firePoint.position, rotation); // sets bullet active from firepoint, with look at given pos
        bullet.GetComponent<Rigidbody>().AddForce(Vector3.forward); // just shot
    }

    private void SpawnObject()
    {
        GameObject gameObject = TPObjectPool.GetFreeObject(MyPoolKey, true); // get any free object (if there is no free object - create new)
        int randIndex = Random.Range(0, spawnPoints.Length); // Get random position from spawnpoints
        TPObjectPool.SetActive(gameObject, true, spawnPoints[randIndex].position); // sets object active on random position
        TPObjectPool.SetActive(this, gameObject, 5, false); // object'll be deactivated after 5 seconds.
        // Shorthand for StartCoroutine(TPObjectPool.SetActive(gameObject, 5, false)) in scripting runtime below 4.x version
    }
}
```
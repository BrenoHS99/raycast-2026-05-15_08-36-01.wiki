## Código completo:
```cs
using System.Collections;
using UnityEngine;

public class EnemyRaycast : MonoBehaviour
{
    private GameObject respawnPoint;

    private void Start()
    {
        respawnPoint = GameObject.FindGameObjectWithTag("Respawn");
        StartCoroutine(shootingLoop());
    }
    // looping de atirar dos inimigos
    IEnumerator shootingLoop()
    {
        Debug.Log("Started while loop");
        while (true)
        {
            Debug.Log("while state start");
            float randomTime = Random.Range(0.5f, 2f);
            yield return new WaitForSeconds(randomTime);
            if (this.gameObject)
            {
                ShootingRaycast();
            }
        }
    }
    // raycast do tiro
    void ShootingRaycast()
    {
        Debug.Log("Shot raycast");
        Ray ray = new Ray(transform.position, transform.forward);
        RaycastHit hit;

        if(Physics.Raycast(ray, out hit, Mathf.Infinity))
        {
            if (hit.transform.CompareTag("Player"))
            {
                hit.transform.position = respawnPoint.transform.position;
                Debug.DrawRay(ray.origin, ray.direction * 1000f, Color.red, 1f);
            }
            else
            {
                Debug.DrawRay(ray.origin, ray.direction * 1000f, Color.blue, 0.3f);
            }
        }
        else
        {
            Debug.DrawRay(ray.origin, ray.direction * 1000f, Color.blue, 0.3f);
        }
    }
}
```
## *Objetivo do código*
O script inteiro se baseia nas funções que cada inimigo irá realizar, atirando **Raycasts** em intervalos de tempos aleatórios que fazem com que o jogador retorne ao ponto inicial ao ser atingido.

### FUNÇÃO LOOP DE ATIRAR:
```cs
IEnumerator shootingLoop()
    {
        Debug.Log("Started while loop");
        while (true)
        {
            Debug.Log("while state start");
            float randomTime = Random.Range(0.5f, 2f);
            yield return new WaitForSeconds(randomTime);
            if (this.gameObject)
            {
                ShootingRaycast();
            }
        }
    }
```
Essa função chama a função **ShootingRaycast()** em intervalos de tempo aleatórios (entre 0.5 e 2 segundos).

### FUNÇÃO DE ATIRAR RAYCAST:
```cs
void ShootingRaycast()
    {
        Debug.Log("Shot raycast");
        Ray ray = new Ray(transform.position, transform.forward);
        RaycastHit hit;

        if(Physics.Raycast(ray, out hit, Mathf.Infinity))
        {
            if (hit.transform.CompareTag("Player"))
            {
                hit.transform.position = respawnPoint.transform.position;
                Debug.DrawRay(ray.origin, ray.direction * 1000f, Color.red, 1f);
            }
            else
            {
                Debug.DrawRay(ray.origin, ray.direction * 1000f, Color.blue, 0.3f);
            }
        }
        else
        {
            Debug.DrawRay(ray.origin, ray.direction * 1000f, Color.blue, 0.3f);
        }
    }
```

Essa é a função que faz atira o **Raycast**, ela retorna o jogador para a posição determinada pelo **GameObject** ***respawnPoint*** caso seja atingido.
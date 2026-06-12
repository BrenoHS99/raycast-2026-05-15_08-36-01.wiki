## Código completo:
```cs
using UnityEngine;

public class EnemySpawner : MonoBehaviour
{
    public GameObject enemyObj;

    // ativado toda vez que o jogador entra no BoxCollider, faz com que gere inimigos em cada EnemySpawner
    private void OnTriggerEnter(Collider other)
    {
        foreach (Transform child in transform)
        {
            Instantiate(enemyObj, child.transform.position, child.transform.rotation);
        }
    }
}
```
## *Objetivo do código*
Tem como principal finalidade a de inserir o objeto de inimigo na posição de cada ***EnemySpawner*** filho toda vez que o jogador entrar na arena.

### FUNÇÃO QUE INVOCA OS INIMIGOS:
```cs
private void OnTriggerEnter(Collider other)
    {
        foreach (Transform child in transform)
        {
            Instantiate(enemyObj, child.transform.position, child.transform.rotation);
        }
    }
```
O **foreach** está ativando a função **Instantiate()** em cada ***EnemySpawner***.
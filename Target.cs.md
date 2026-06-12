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
Tem como objetivo principal manipular os objetos de alvo, principalmente em destruí-los.

### FUNÇÃO QUE APENAS DESTRÓI O ALVO:
```cs
public IEnumerator destroyTarget()
    {
        destroying = true;
        render.material.color = Color.red;
        yield return new WaitForSeconds(0.3f);
        if(this.gameObject != null)
        {
            spawnerScript.targetAmount--;
            gameController.score += gameController.scoreGainAmount;
            Destroy(this.gameObject);
        }
    }
```
Essa função destrói o alvo imediatamente, sendo feita para ser acessível através de outro código, no caso o de **Raycast**.

### FUNÇÃO QUE DESTRÓI O ALVO DEPOIS DE UM TEMPO:
```cs
public IEnumerator despawnTarget()
    {
        yield return new WaitForSeconds(1f);
        if (!destroying)
        {
            render.material.color = Color.violet;
        }
        yield return new WaitForSeconds(0.5f);
        if (this.gameObject != null && !destroying)
        {
            spawnerScript.targetAmount--;
            gameController.score -= gameController.scoreLossAmount;
            Destroy(this.gameObject);
        }
    }
```
Essa função faz com que o alvo desapareça depois de um determinado intervalo de tempo (1.5 segundos), feita para ser acessível através de outro código, nesse caso o código que faz com que o alvo seja instanciado.
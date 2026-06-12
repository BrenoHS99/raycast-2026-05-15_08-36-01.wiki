## Código completo:
```cs
using System.Collections;
using TMPro;
using UnityEngine;

public class Target : MonoBehaviour
{
    private Renderer render;
    public bool destroying = false;

    private GameObject targetSpawner;
    private TargetSpawning spawnerScript;

    private GameObject gameControllerObj;
    private GameController gameController;

    // Start is called once before the first execution of Update after the MonoBehaviour is created
    void Start()
    {
        render = GetComponent<Renderer>();
        targetSpawner = transform.parent.gameObject;
        spawnerScript = targetSpawner.GetComponent<TargetSpawning>();
        render.material.color = Color.yellow;
        StartCoroutine(despawnTarget());
        gameControllerObj = GameObject.FindGameObjectWithTag("GameController");
        gameController = gameControllerObj.GetComponent<GameController>();
    }

    // funcao que destroi o alvo quando clicado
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
    // funcao que destroi o alvo se ele nao for clicado por um tempo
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
Essa função faz com que o alvo seja destruído depois de um determinado intervalo de tempo sem ser clicado (1.5 segundos), alterando sua cor para violeta quando estiver faltando 0.5 segundos. Feita para ser acessível através de outro código, nesse caso o código que faz com que o alvo seja instanciado.
## Código completo:
```cs
using UnityEngine;
using UnityEngine.VFX;

public class SpeedMultiplier : MonoBehaviour
{
    public GameObject spawnerGameObject;
    TargetSpawning spawnerScript;

    // Start is called once before the first execution of Update after the MonoBehaviour is created
    void Start()
    {
        spawnerScript = spawnerGameObject.GetComponent<TargetSpawning>();
    }
    // funcao que altera o multiplicador de velocidade do spawnerScript
    public void SpeedAmount(float amount)
    {
        if(amount == 0)
        {
            spawnerScript.paused = true;
        }
        else if(amount > 0)
        {
            spawnerScript.paused = false;
            spawnerScript.speedMultiplier = amount;
        }
        
    }
}
```
## *Objetivo do código*
Esse script faz com que seja possível alterar a velocidade em que os alvos surgem, facilitando a configuração através de outros scripts, utilizando de uma função pública.

### FUNÇÃO QUE ALTERA A VELOCIDADE:
```cs
public void SpeedAmount(float amount)
    {
        if(amount == 0)
        {
            spawnerScript.paused = true;
        }
        else if(amount > 0)
        {
            spawnerScript.paused = false;
            spawnerScript.speedMultiplier = amount;
        }
        
    }
```
Essa função altera a variável ***speedMultiplier*** do objeto que invoca os alvos, também define ***paused*** como **true** caso o valor da velocidade seja 0.
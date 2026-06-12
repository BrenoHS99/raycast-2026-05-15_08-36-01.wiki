## Código completo:
```cs
using UnityEngine;

public class Button : MonoBehaviour
{
    public GameObject speedMultiplier;
    private SpeedMultiplier speedScript;

    public float speedChanging;

    private void Start()
    {
        speedScript = speedMultiplier.GetComponent<SpeedMultiplier>();
    }

    // funcao que muda a velocidade de spawn dos alvos
    public void ChangeSpeed(float amount)
    {
        speedScript.SpeedAmount(speedChanging);
    }
}
```
## *Objetivo do código*
Esse script foi feito apenas para criar uma função pública para os botões que modificam a variável de velocidade do **GameObject** ***SpeedMultiplier.***<br>
### FUNÇÃO QUE ALTERA A VELOCIDADE:
```cs
public void ChangeSpeed(float amount)
    {
        speedScript.SpeedAmount(speedChanging);
    }
```
Dessa forma, é possível chamar a função através de outros scripts.
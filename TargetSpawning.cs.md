## Código completo:
```cs
using System.Collections;
using TMPro;
using UnityEngine;

public class TargetSpawning : MonoBehaviour
{
    public float targetAmount = 0f;
    public GameObject target;

    public float speedMultiplier = 1f;

    public bool paused = false;

    // Start is called once before the first execution of Update after the MonoBehaviour is created
    void Start()
    {
        StartCoroutine(SpawnLoop());
    }

    // looping de spawn dos alvos
    IEnumerator SpawnLoop()
    {
        while (true)
        {
            yield return new WaitForSeconds(1f / speedMultiplier);
            if (targetAmount < 20f && !paused)
            {
                targetAmount++;
                Vector3 randomPosition = new Vector3(
                    Random.Range(-4,4),
                    0,
                    Random.Range(-4, 4)
                    );
                GameObject targetClone = Instantiate(target, transform.position, transform.rotation, this.gameObject.transform);
                targetClone.transform.localPosition = randomPosition;
                targetClone.transform.localScale = new Vector3(1.4f, 0.1f, 0.8f);
            }
        }
    }
}
```
## *Objetivo do código*
Esse script faz com que alvos sejam instanciados em posições aleatórias do objeto plano.

### FUNÇÃO QUE INSTANCIA OS ALVOS:
```cs
IEnumerator SpawnLoop()
    {
        while (true)
        {
            yield return new WaitForSeconds(1f / speedMultiplier);
            if (targetAmount < 20f && !paused)
            {
                targetAmount++;
                Vector3 randomPosition = new Vector3(
                    Random.Range(-4,4),
                    0,
                    Random.Range(-4, 4)
                    );
                GameObject targetClone = Instantiate(target, transform.position, transform.rotation, this.gameObject.transform);
                targetClone.transform.localPosition = randomPosition;
                targetClone.transform.localScale = new Vector3(1.4f, 0.1f, 0.8f);
            }
        }
    }
```
Essa função ela instancia alvos em loop a cada determinados intervalos de tempo, sendo divididos pela variável ***speedMultiplier*** para ser aplicada a velocidade de geração. Cada alvo é instanciado em uma posição aleatória, como é possível perceber na variável ***randomPosition***, que possui 2 **Random.Range()** que geram um número aleatório entre 2 valores.
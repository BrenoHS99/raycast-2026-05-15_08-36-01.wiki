## Código completo:
```cs
using Unity.VisualScripting;
using UnityEngine;
using System.Collections;

public class Raycast : MonoBehaviour
{
    public LayerMask hitMask;
    private GameController gameController;

    private void Start()
    {
        gameController = GetComponent<GameController>();
    }

    // Update is called once per frame
    void Update()
    {
        Ray ray = Camera.main.ViewportPointToRay(new Vector3(0.5f, 0.5f, 0));
        RaycastHit hit;

        // raycast a partir do centro até o mouse com o botão esquerdo
        if (Input.GetMouseButtonDown(0) && Cursor.lockState != CursorLockMode.Locked)
        {
            TargetRay();
        }
        // raycast do centro da tela até pra frente
        if (Input.GetMouseButtonDown(0) && Cursor.lockState != CursorLockMode.None)
        {
            if (Physics.Raycast(ray, out hit, Mathf.Infinity, hitMask))
            {
                if (hit.transform.name == "TargetSpawning" || hit.transform.CompareTag("Target"))
                {
                    TargetRay();
                }
                if (hit.transform.CompareTag("Button"))
                {
                    Button buttonScript = hit.transform.GetComponent<Button>();

                    buttonScript.ChangeSpeed(buttonScript.speedChanging);
                }
                if (hit.transform.CompareTag("Enemy"))
                {
                    hitPositions(hit.point);
                    gameController.score += gameController.scoreGainAmount;
                    Destroy(hit.transform.gameObject);
                }
            }
        }
        // raycast que aparece o texto de clicar nos botoes
        if (Physics.Raycast(ray, out hit, Mathf.Infinity, hitMask))
        {
            string buttonTxt = "Press Left Mouse to interact";
            if (hit.transform.CompareTag("Button"))
            {
                gameController.ScreenTextDisplay(buttonTxt);
            }
            else if (gameController.GetScreenText() == buttonTxt)
            {
                gameController.ScreenTextDisplay("");
            }
        }
    }
    // raycast de acertar os alvos
    void TargetRay()
    {
        Ray ray = Camera.main.ScreenPointToRay(Input.mousePosition);
        RaycastHit hit;
        if (Physics.Raycast(ray, out hit, Mathf.Infinity, hitMask))
        {
            StartCoroutine(hitPositions(hit.point));
            if (hit.transform.CompareTag("Target"))
            {
                Target targetScript = hit.transform.GetComponent<Target>();
                if (targetScript.destroying == false)
                {
                    StartCoroutine(targetScript.destroyTarget());
                }

                Debug.DrawRay(ray.origin, ray.direction * 20f, Color.yellow, 1f);
            }
            else
            {
                Debug.DrawRay(ray.origin, ray.direction * 20f, Color.blue, 1f);
            }
        }
    }
    // criacao de objeto primitivo no ponto de acerto dos raycasts
    IEnumerator hitPositions(Vector3 position)
    {
        GameObject hitSphere = GameObject.CreatePrimitive(PrimitiveType.Sphere);
        hitSphere.transform.localScale = new Vector3(0.6f, 0.6f, 0.6f);
        hitSphere.transform.position = position;
        Renderer hitSphereRender = hitSphere.GetComponent<Renderer>();
        hitSphereRender.material.color = Color.purple;
        yield return new WaitForSeconds(0.5f);
        Destroy(hitSphere);
    }
}
```
## *Objetivo do código*
Esse é o script na qual a maioria dos **Raycasts** irão acontecer, com origem no jogador. Na qual são atirados o **Raycast** a partir do meio da tela (**ViewportPointToRay**) e o **Raycast** a partir do meio da tela até o cursor (**ScreenPointToray**), cada um com funções diferentes.

### FUNÇÃO QUE ATIRA UM RAYCAST ATÉ O CURSOR:
```cs
void TargetRay()
    {
        Ray ray = Camera.main.ScreenPointToRay(Input.mousePosition);
        RaycastHit hit;
        if (Physics.Raycast(ray, out hit, Mathf.Infinity, hitMask))
        {
            StartCoroutine(hitPositions(hit.point));
            if (hit.transform.CompareTag("Target"))
            {
                Target targetScript = hit.transform.GetComponent<Target>();
                if (targetScript.destroying == false)
                {
                    StartCoroutine(targetScript.destroyTarget());
                }

                Debug.DrawRay(ray.origin, ray.direction * 20f, Color.yellow, 1f);
            }
            else
            {
                Debug.DrawRay(ray.origin, ray.direction * 20f, Color.blue, 1f);
            }
        }
    }
```
Essa função está atirando um **Raycast** até aonde o cursor acertar, fazendo com que ao colidir com algum objeto que seja classificado como "Alvo", esse alvo será destruído por chamar sua função própria que aplica uma cor antes de ser destruído. Além disso, chama a função hitPositions ao acertar qualquer coisa.

### FUNÇÃO QUE CRIA OBJETO PRIMITIVO AO ACERTAR ALGO:
```cs
IEnumerator hitPositions(Vector3 position)
    {
        GameObject hitSphere = GameObject.CreatePrimitive(PrimitiveType.Sphere);
        hitSphere.transform.localScale = new Vector3(0.6f, 0.6f, 0.6f);
        hitSphere.transform.position = position;
        Renderer hitSphereRender = hitSphere.GetComponent<Renderer>();
        hitSphereRender.material.color = Color.purple;
        yield return new WaitForSeconds(0.5f);
        Destroy(hitSphere);
    }
```

Essa função está criando um objeto primitivo de esfera, através do comando **GameObject.CreatePrimitive()**, após isso são aplicadas a sua escala, sua posição e sua cor (roxa). Feita para ser possível identificar aonde os **Raycasts** estão acertando.

## Explicação completa do void Update():

### Botão esquerdo com o mouse destravado:
```cs
if (Input.GetMouseButtonDown(0) && Cursor.lockState != CursorLockMode.Locked)
        {
            TargetRay();
        }
```
Isso chama a função ***TargetRay()*** quando o botão esquerdo do mouse é pressionado e o mouse está travado no meio da tela.

### Botão esquerdo com o mouse travado
```cs
if (Input.GetMouseButtonDown(0) && Cursor.lockState != CursorLockMode.None)
        {
            if (Physics.Raycast(ray, out hit, Mathf.Infinity, hitMask))
            {
                if (hit.transform.name == "TargetSpawning" || hit.transform.CompareTag("Target"))
                {
                    TargetRay();
                }
                if (hit.transform.CompareTag("Button"))
                {
                    Button buttonScript = hit.transform.GetComponent<Button>();

                    buttonScript.ChangeSpeed(buttonScript.speedChanging);
                }
                if (hit.transform.CompareTag("Enemy"))
                {
                    hitPositions(hit.point);
                    gameController.score += gameController.scoreGainAmount;
                    Destroy(hit.transform.gameObject);
                }
            }
        }
```
Esse bloco de código chama uma série de funções com diversas condicionais quando o botão esquerdo do mouse for pressionado e ele estiver travado na tela, sendo essas condicionais:

```cs
if (hit.transform.name == "TargetSpawning" || hit.transform.CompareTag("Target"))
{
    TargetRay();
}
```
Ela replica a mesma coisa que aconteceria com o mouse destravado.

```cs
if (hit.transform.CompareTag("Button"))
{
    Button buttonScript = hit.transform.GetComponent<Button>();

    buttonScript.ChangeSpeed(buttonScript.speedChanging);
}
```
Ela é ativada quando o raio detectar algum botão, assim chamando a sua função de alterar a velocidade do ***SpeedMultiplier***.

```cs
if (hit.transform.CompareTag("Enemy"))
{
    hitPositions(hit.point);
    gameController.score += gameController.scoreGainAmount;
    Destroy(hit.transform.gameObject);
}
```
Essa condicional detecta se o raio atingiu um inimigo, e faz com que o inimigo seja destruído se verdadeiro.

### Olhar diretamente para um botão:
```cs
if (Physics.Raycast(ray, out hit, Mathf.Infinity, hitMask))
        {
            string buttonTxt = "Press Left Mouse to interact";
            if (hit.transform.CompareTag("Button"))
            {
                gameController.ScreenTextDisplay(buttonTxt);
            }
            else if (gameController.GetScreenText() == buttonTxt)
            {
                gameController.ScreenTextDisplay("");
            }
        }
```
Essa condicional faz com que apareça o texto de interação com o botão quando o jogador olha diretamente pra ele, atirando **Raycasts** diversas vezes até acertar em um botão.
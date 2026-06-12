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
Esse é o script na qual a maioria dos **Raycasts** irão acontecer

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
## Código completo:
```cs
using System.Collections;
using TMPro;
using UnityEngine;

public class GameController : MonoBehaviour
{
    public float score = 0f;

    public GameObject scoreTxtObj;
    private TextMeshProUGUI scoreTxt;

    public float scoreGainAmount;
    public float scoreLossAmount;

    public GameObject screenTextObj;
    private TextMeshProUGUI screenText;

    // Start is called once before the first execution of Update after the MonoBehaviour is created
    void Start()
    {
        scoreTxt = scoreTxtObj.GetComponent<TextMeshProUGUI>();
        screenText = screenTextObj.GetComponent<TextMeshProUGUI>();
    }

    // Update is called once per frame
    void Update()
    {
        scoreTxt.text = "Score: " + score;
    }

    // muda o display de texto da tela
    public void ScreenTextDisplay(string text)
    {
        screenText.text = text;
    }
    // retorna o display de texto atual da tela
    public string GetScreenText()
    {
        return screenText.text;
    }
}
```
## *Objetivo do código*
É um script que foca em manipular qualquer alguns elementos gerais do projeto, como o sistema de pontuação e os textos que aparecem na tela.

### FUNÇÃO QUE MUDA O TEXTO DE *SCORE*:
```cs
void Update()
    {
        scoreTxt.text = "Score: " + score;
    }
```
Essa função está mudando o texto visível de pontuação na tela para se igualar à variável ***score***, atualizando a cada frame.

### FUNÇÃO QUE MUDA O TEXTO DA TELA:
```cs
public void ScreenTextDisplay(string text)
    {
        screenText.text = text;
    }
```
Essa função ela muda o texto que fica um pouco abaixo do meio da tela, feito para indicar aonde é possível interagir e qual botão pressionar, como os botões que mudam o texto para "Press Left Mouse to interact".

### FUNÇÃO QUE RETORNA O TEXTO DA TELA:
```cs
public string GetScreenText()
    {
        return screenText.text;
    }
```
Essa função pega qual o texto atual que está presente na tela, feito para ser usado por outros scripts para pegar o texto e tendo a possibilidade de usar em condicionais.
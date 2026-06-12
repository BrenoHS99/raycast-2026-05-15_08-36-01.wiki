# Projeto Raycast
_Autores:_<br>
_Breno Henrique da Silva Souza_<br>
_Gabriel Coutinho Baptista_
<br><br><br><br>
Projeto que mostra as 3 principais funcionalidades do **Raycast**, sendo elas o **Raycast** a partir de um objeto, **ViewportPointToRay** e **ScreenPointToRay**.<br>
Essas funções são demonstradas a partir de pequenos jogos simples de tiro ao alvo e de derrotar inimigos.
Algumas das suas funcionalidades incluem, mas não se resumem a: Disparo, Detecção de alvo, Pontuação e Movimentação.

***

## *SUMÁRIO*
- [Button.cs](https://github.com/BrenoHS99/raycast-2026-05-15_08-36-01/wiki/Button.cs) <br>
- [EnemyRaycast.cs](https://github.com/BrenoHS99/raycast-2026-05-15_08-36-01/wiki/EnemyRaycast.cs) <br>
- [EnemySpawner.cs](https://github.com/BrenoHS99/raycast-2026-05-15_08-36-01/wiki/EnemySpawner.cs) <br>
- [GameController.cs](https://github.com/BrenoHS99/raycast-2026-05-15_08-36-01/wiki/GameController.cs) <br>
- [Raycast.cs](https://github.com/BrenoHS99/raycast-2026-05-15_08-36-01/wiki/Raycast.cs) <br>
- [SpeedMultiplier.cs](https://github.com/BrenoHS99/raycast-2026-05-15_08-36-01/wiki/SpeedMultiplier.cs) <br>
- [Target.cs](https://github.com/BrenoHS99/raycast-2026-05-15_08-36-01/wiki/Target.cs) <br>
- [TargetSpawning.cs](https://github.com/BrenoHS99/raycast-2026-05-15_08-36-01/wiki/TargetSpawning.cs)

## *OBJETIVO*
Com esse **FPS Sandbox Raycast**, aplicaremos conhecimentos relacionados ao uso de **Raycast** e suas vertentes em um jogo simples que se assemelha a um "aim trainer". (Ex: Aimlabs) Assim, reforçando fundamentos e potencialmente aprendendo novas funcionalidades e mecânicas no caminho, tanto em **Unity** quanto em **C#**.

## *MECÂNICAS* <br>

- *Sistema de tiro utilizando **Raycast*** <br>

Dentro da área inicial do jogo, alvos aparecem na parede e são eliminados utilizando o botão esquerdo e o cursor do mouse em um tempo determinado. 
O sistema de **Raycast** segue um fluxo simples de ser lançado a partir do clique, verificar colisão e então retornar os valores.<br>

- *Sistema de alvos*<br>

Nessa área, os alvos são distribuídos aleatoriamente em um espaço pré-determinado, e após alguns segundos se autodestroem caso não sejam eliminados. A eliminação dos alvos se relaciona diretamente com o sistema de pontuação (*score*).

- *Sistema de Mudança de Velocidade*<br>

Próximo aos alvos, existem botões que quando pressionados, alteram a velocidade com qual os alvos aparecem e desaparecem na área.
Esse sistema pode ser usado para testar as habilidades do jogador e seu tempo de reação, reforçando a dificuldade do jogo.

- *Sistema de "Inimigos"*<br>

Saindo da área dos alvos normais, o jogador pode encontrar outros alvos vermelhos estáticos em posições estratégicas. Eles atiram em intervalos aleatórios de tempo em direção reta, retornando o jogador ao ponto de início caso seja atingido, se assemelham à formas humanoides para passar uma sensação de estar enfrentando inimigos reais.

## *LINK REPOSITÓRIO*
https://github.com/BrenoHS99/raycast-2026-05-15_08-36-01.git

***
### *ASSETS USADOS*
[Kinematic Character Controller](https://assetstore.unity.com/packages/tools/physics/kinematic-character-controller-99131)

### *REFERÊNCIAS*
- [Unity Documentation - Random.Range](https://docs.unity3d.com/6000.4/Documentation/ScriptReference/Random.Range.html)
- [Unity Documentation - GameObject.CreatePrimitive](https://docs.unity3d.com/6000.4/Documentation/ScriptReference/GameObject.CreatePrimitive.html)
- [Unity Documentation - Physics.Raycast](https://docs.unity3d.com/6000.4/Documentation/ScriptReference/Physics.Raycast.html)
- [Unity Documentation - Camera.ViewportPointToRay](https://docs.unity3d.com/6000.4/Documentation/ScriptReference/Camera.ViewportPointToRay.html)

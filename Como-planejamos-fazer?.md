**# **Cenas e Navegação: Cenas para representar o menu, a pizzaria e o bairro das entregas. Gerencie a navegação entre elas de acordo com a progressão do jogo.

Personagem com controlador: Este controlador vai permitir a movimentação, pulo, agachamento e outras interações necessárias.

Física e Colisões: Usando a física do Unity vamos controlar a interação entre o personagem e o ambiente, bem como colisões com obstáculos e clientes.

Controle do Tempo: Um cronômetro para medir o tempo restante para a conclusão das entregas.

Interface do Usuário (UI): Interfaces para exibir informações como o cronômetro, quantidade de pizzas entregues, pontuação, etc.

Gerenciamento de Objetos: Criação e destruição de objetos como recompensas, obstáculos e clientes conforme necessário.

Scripting: Scripts em C# para criar a lógica do jogo, controlar a pontuação, ações do personagem, gerenciamento do tempo, etc.

Movimento do Cenário: Cenário com sensação de corrida.

Áudio: Efeitos sonoros e música de fundo para tornar o jogo mais imersivo.

Pooling: Para reutilizar objetos (como pizzas e obstáculos) em vez de criar e destruir constantemente, melhorando a performance.


***


## Deveremos usar os seguintes comandos:
Animation - criar animações

Rigidbody2D - para poder aplicar física no personagem

CharacterController - Para realizar a movimentação básica

BoxCollider2D/ CircleCollider2D - Colisão dos objetos

Physics2D.Raycast() - Para fazer os raios de uma colisão no ambiente

Coroutine - Para gerar um temporizador

Canvas - Interface do usuário

Text - Textos da interface

Image - Imagens da interface

Destroy - Destruir objetos da cena

AudioSource - Usado para reproduzir sons

Scripts em C# para fazer a lógica do jogo

Entre outros...
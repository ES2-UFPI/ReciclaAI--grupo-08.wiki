## O projeto segue a arquitetura Model–View–Controller (MVC):

* Model (M): responsável pela lógica de dados, representando as entidades do sistema (usuários, resíduos, relatórios, coletas etc.).
* View (V): responsável pela interface com o usuário, exibindo as informações e recebendo entradas.
* Controller (C): responsável por orquestrar a comunicação entre Model e View, aplicando regras de negócio.

Essa separação permite manter o código organizado, facilitar testes, e dar flexibilidade para futuras expansões.

<img src="https://github.com/ES2-UFPI/ReciclaAI--grupo-08/blob/main/arquitetura%20MVC.png" width="480" height="270"/>

### Relação entre as entidades e fluxo

<img src="https://github.com/ES2-UFPI/ReciclaAI--grupo-08/blob/main/Untitled%20Diagram.drawio.png" width="480" height="270"/>

## Integração das Ferramentas

* Camada de Apresentação (View)
  * Implementada no front-end. Responsável por exibir as telas, gráficos, relatórios e formulários. Comunica-se com a camada de controle por meio de requisições à API.
* Camada de Controle (Controller)
  * Implementada no back-end. Processa as requisições vindas do front-end. Aplica regras de negócio, validações e orquestra o fluxo de dados.
* Camada de Dados (Model)
  * Representa as entidades principais (usuário, resíduos, coleta, relatório, etc.). Garante persistência dos dados. Comunica-se com a camada de controle por meio de consultas e atualizações.

Esse desenho garante que mudanças em uma camada não impactem diretamente as demais, facilitando manutenção e escalabilidade.

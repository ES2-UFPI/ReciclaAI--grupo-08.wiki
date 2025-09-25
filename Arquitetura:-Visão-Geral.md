# Visão Geral da Arquitetura

O projeto segue a arquitetura Model–View–Controller (MVC):

* Model (M): responsável pela lógica de dados, representando as entidades do sistema (usuários, resíduos, relatórios, coletas etc.).
* View (V): responsável pela interface com o usuário, exibindo as informações e recebendo entradas.
* Controller (C): responsável por orquestrar a comunicação entre Model e View, aplicando regras de negócio.

Essa separação permite manter o código organizado, facilitar testes, e dar flexibilidade para futuras expansões.

<img src="https://github.com/ES2-UFPI/ReciclaAI--grupo-08/blob/main/arquitetura%20MVC.png" width="480" height="270"/>

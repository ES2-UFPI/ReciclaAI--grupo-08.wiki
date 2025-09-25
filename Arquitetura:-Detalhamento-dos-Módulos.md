Esta seção aprofunda na arquitetura e implementação dos módulos principais do sistema ReciclaAi, detalhando o fluxo de execução, os componentes envolvidos e a aplicação de padrões de projeto para funcionalidades chave.

## Módulo de Gestão de Usuários e Autenticação
Móddulo responsável por todo o ciclo de vida do usuário, desde seu registro e autenticação até a gestão de seu perfil e permissões. Garante a segurança e a identidade dos atores no sistema.

**Principais Funcionalidades:**

- Cadastro de usuário com diferentes perfis (Produtor, Coletor, cooperativa).
- Autenticação via API com JWT (Login/Logout).
- Gerenciamento de perfil e endereços.

### Funcionalidade: Cadastro de Usuário
Aplicamos o padrão Factory Method para criar diferentes tipos de usuários de forma desacoplada e extensível.
#### Fluxo de Execução e Padrão de Projeto (Factory Method):

O processo de registro é coordenado pelo Controller (ViewSet do Django), que recebe os dados enviados pelo formulário no React. Para evitar uma lógica condicional extensa e de difícil manutenção no Controller, a criação da instância correta do usuário é delegada à UsuarioFactory.
Essa fábrica atua como um especialista: a partir do tipo de perfil informado (“PRODUTOR” ou “COLETOR”) e dos dados do novo usuário, ela seleciona internamente a classe de modelo apropriada e invoca o método de construção específico. Esse método pode incluir lógicas próprias, como a definição de permissões iniciais ou a criação de perfis relacionados.
Essa abordagem desacopla o Controller da lógica de instanciação, resultando em um sistema mais organizado, limpo e fácil de manter. Além disso, facilita a expansão futura com novos tipos de perfil sem a necessidade de alterar o código do Controller.
#### Diagrama
<img width="1920" height="1080" alt="Funcionalidade - Cadastro de usuariios" src="https://github.com/user-attachments/assets/aa5ce208-faa7-4381-a59c-ea858d4fa8cb" />

## Módulo de Coletas e logística

Gerencia todo o processo de coleta, desde o agendamento inicial até a confirmação final, conectando produtores e coletores.

*Principais Funcionalidades:*

Agendamento de Coleta com data e hora.
Busca de Receptores de Recicláveis.
Solicitação de confirmação de coleta.
Notificação de coleta próxima.

### Funcionalidade: Agendamento de Coleta
Quando um usuário agenda uma coleta, o Controller da API aciona o ColetaService para orquestrar as operações. Após salvar os dados no banco, o serviço precisa notificar os atores envolvidos. Em vez de lidar diretamente com buscas geográficas, envio de push ou e-mails, essa responsabilidade é delegada ao NotificacaoFacade. Esse Facade expõe um método simples (enviar_notificacao_novo_agendamento) e, internamente, coordena múltiplos subsistemas, simplificando a integração e reduzindo o acoplamento, permitindo que o ColetaService permaneça focado em sua responsabilidade principal.

#### Diagrama
<img width="3840" height="1615" alt="agendamento de coleta" src="https://github.com/user-attachments/assets/bc7767d6-8bf1-460e-b29d-9ed068d15a36" />


## Módulo de relatório e engajamento
Focado em manter o usuário motivado e informado. Transforma os dados brutos de coletas em métricas de impacto, relatórios e um sistema de recompensas.

Relatório de ganhos e Relatório de impacto ambiental.
Retrospectiva mensal.
Sistema de recompensas gamificado.
Lembrete de reciclagem.

### Funcionalidade: Sistema de recompensa gamificado

A gamificação funciona de forma reativa: quando o modelo Coleta tem o status alterado para “Realizada” e é salvo, o Django emite um sinal. O módulo de gamificação, inscrito nesse sinal como Observer, é automaticamente acionado e dispara o GamificacaoService, que calcula pontos e verifica medalhas. Esse mecanismo desacopla totalmente o modelo do sistema de gamificação, tornando-o extensível.

#### Workflow

<img width="720" height="1080" alt="Workflow - sistema de recompensas gamificado" src="https://github.com/user-attachments/assets/3213a6c8-0975-4577-87ee-a971b410a83d" />






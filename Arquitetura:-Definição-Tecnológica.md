
A solução foi desenhada considerando a necessidade de manter separação clara entre camadas, garantindo escalabilidade, manutenibilidade e segurança. A arquitetura adota o padrão MVC (Model-View-Controller), onde cada componente tecnológico foi escolhido de forma a otimizar tanto o desenvolvimento quanto a execução da aplicação.

## Front-end

A camada de interface com o usuário é construída com React, uma biblioteca moderna e consolidada no mercado para criação de interfaces dinâmicas e responsivas.

Linguagem: O React utiliza JavaScript (ou TypeScript, caso seja adotado futuramente), permitindo a criação de componentes reutilizáveis que organizam de forma clara a lógica de apresentação.

SPA (Single Page Application): A aplicação será estruturada como uma SPA, carregando recursos de forma dinâmica e garantindo maior fluidez na navegação.

Estilização: Ferramentas como CSS Modules ou TailwindCSS podem ser adotadas para garantir consistência visual e reduzir complexidade de folhas de estilo.

Gerenciamento de rotas: O React Router será utilizado para lidar com a navegação entre páginas como login, dashboard e relatórios sem recarregar o navegador.

Esse conjunto permite que a interface seja intuitiva, responsiva e escalável, garantindo que alterações futuras possam ser feitas sem comprometer a usabilidade.

## Back-end

O back-end foi projetado com Django, um framework web robusto baseado em Python, que já adota de forma nativa o padrão MVC (no caso, MTV — Model, Template, View).

Linguagem: Python, por sua clareza, grande comunidade e vasta biblioteca de pacotes.

Framework: Django oferece um conjunto completo de ferramentas, incluindo autenticação, administração nativa e integração facilitada com bancos de dados relacionais.

API REST: A comunicação entre front e back será feita via Django REST Framework (DRF), que fornece endpoints estruturados, seguros e escaláveis para consumo pelo React.

Segurança: Django provê nativamente proteção contra ataques comuns como SQL Injection, Cross-Site Request Forgery (CSRF) e Cross-Site Scripting (XSS).

Essa base tecnológica garante que a lógica de negócio seja centralizada, organizada e fácil de expandir com novas funcionalidades.

## Banco de Dados

A camada de persistência será implementada no PostgreSQL, um Sistema Gerenciador de Banco de Dados Relacional (SGBDR) amplamente reconhecido por sua robustez.

Motivos da escolha: O PostgreSQL é confiável, seguro, open-source e altamente escalável, além de oferecer suporte avançado a consultas complexas, índices e integridade referencial.

Integração: O Django possui suporte nativo ao PostgreSQL, facilitando a configuração, manipulação e migrações automáticas de schema.

Persistência: Através do ORM do Django, os dados poderão ser manipulados de forma transparente, sem a necessidade de escrever queries SQL manualmente na maior parte dos casos.


<img width="1500" height="1500" alt="Diagrama de implantação" src="https://github.com/user-attachments/assets/2d729ec3-0200-4ce7-be2c-679f2a3b0971" />






**Cliente:** o usuário acessa via navegador ou aplicativo mobile (que consome a API).
Frontend Hosting: o React gera arquivos estáticos (HTML, JS, CSS) que serão hospedados em serviços gratuitos como Vercel ou Netlify, otimizados para entrega rápida.

**Backend Hosting:** o Django REST API será hospedado em Render, Railway ou PythonAnywhere, todos com plano gratuito suficiente para testes acadêmicos.

**Banco de Dados:** PostgreSQL será provisionado no Supabase (opção gratuita e com painel), ou no próprio Render. O Supabase oferece um painel de gerenciamento web, que permite visualizar e editar os dados diretamente (semelhante ao Django Admin, mas mais moderno), gerenciar tabelas e executar queries SQL.Fornece as credenciais de conexão necessárias para que a nossa aplicação Django se conecte a ele de forma segura pela internet. a Camada gratuita é suficiente para desenvolvimento e para uma aplicação com tráfego moderado.

**Serviços Externos:**
Firebase Cloud Messaging → para notificações push.

Google Maps API → para geolocalização dos pontos de coleta.

# Tecnologias Front-End
O front-end é a cara do nosso projeto, cuja plataforma é web. Essa camada é vital pois será é a principal responsável pela experiência do usuário e é ela que deverá abstrair os processamentos internos do back-end e do banco de dados, transparecendo para o usuário como um sistema fluido, poderoso, moderno e confiável.

## Fundamentos de Front-end (HTML e CSS)
### HTML (HyperText Markup Language)
É a espinha dorsal de qualquer página web. Define a semântica e a estrutura lógica do conteúdo usando tags (ex: `<header>, <p>, <a>`). O navegador usa o HTML para construir a árvore DOM (Document Object Model) com a qual o JavaScript e o CSS interagem.

### CSS (Cascading Style Sheets)
Controla a apresentação visual dos elementos HTML, separando o conteúdo da estética. Define layouts (Flexbox, Grid), cores, tipografia, e a responsividade da interface para diferentes dispositivos.

## Node.js
É um ambiente de execução que permite que o JavaScript seja executado fora do navegador, usando o motor V8 do Google Chrome. Isso é crucial para rodar o servidor de desenvolvimento (que constrói e serve sua aplicação React) e para tarefas de back-end (como APIs). Nesse projeto em específico,usaremos o Node apenas para o front.

### Instalação
> 1. Acesse [o site oficial](https://nodejs.org/en/download);
> 2. Selecione suas opções de sistema operacional e método de instalação;
> 3. Baixe e instale a versão LTS (Long-Term Support) mais recente;
> 4. Opte entre gerenciadores de pacote npm, pnpm ou yarn;
> 5. Verifique se a instalação foi bem sucedida:
> `node -v` e `npm -v`;

### npm vs. pnpm
São ferramentas essenciais para gerenciar as dependências do projeto (bibliotecas e pacotes de terceiros). O npm é o padrão, que já vem instalado junto com a instalçao do Node. Já o pnpm é mais rápido e eficiente em disco, pois utiliza um repositório de conteúdo global (content-addressable store), onde cada pacote é instalado apenas uma vez e os projetos usam links simbólicos, economizando muito espaço.
 
Existem outras vantagens na utilização do pnpm, por isso é mais recomendável, no entanto a escolha é pessoal e é preciso destacar que não é indicado usar os dois de forma alternada em um mesmo projeto. Portanto, se escolher um ou outro, permaneça utilizando-o até o fim. Instalação do pnpm através do npm:

`npm install -g pnpm`
Para outras maneiras de instalar o pnpm consulte a [documentação oficial](https://pnpm.io/)

### Vite
É um bundler (empacotador) de nova geração. Seu principal diferencial é o uso de módulos ES nativos para servir o código no ambiente de desenvolvimento, resultando em um tempo de inicialização quase instantâneo e atualizações rápidas (Hot Module Replacement - HMR). É o substituto moderno de ferramentas como Webpack e Create React App. Sua utilização facilita a criação de projetos, como mostraremos na vídeo aula.

## TypeScript (TS) e TSX
O TS adiciona tipos estáticos explícitos (ex: string, number, boolean) ao JavaScript, famoso por sua fraca tipagem e pelos erros que podem ser causados por causa disso. O código TS é compilado para JavaScript puro, então não há grandes diferenças entre os dois. Se você já possui conhecimentos em JS, o TS não representará problema algum. Ele atua como um sistema de documentação viva e um detector de erros em tempo de desenvolvimento, garantindo uma experiência mais confiável de programação.

Por outro lado, o TSX é uma extensão de arquivo que permite usar a sintaxe JSX (JavaScript XML) junto com a tipagem do TypeScript. A tipagem é crucial para garantir que as props (propriedades) passadas entre os componentes estejam corretas.

Como fazer uma tipagem de prop:

```
// Definindo a interface (contrato) das propriedades
interface BotaoProps {
  texto: string;
  onClick: (evento: React.MouseEvent) => void; // Tipagem para função de clique
}

// Componente recebe as props tipadas
const Botao = ({ texto, onClick }: BotaoProps) => {
  return <button onClick={onClick}>{texto}</button>;
};
```

## React para Web
O React é uma biblioteca focada na camada de visualização. Seu conceito chave é o Virtual DOM, uma representação em memória da UI que permite ao React otimizar a atualização da DOM real, garantindo performance. Você constrói a UI como uma árvore de componentes independentes e reutilizáveis.

### Criação rápida de projeto (Vite + TypeScript):
```pnpm create vite meu-projeto-react --template react-ts
cd meu-projeto-react
pnpm install 
pnpm run dev
```
Para uma criação mais detalhada, confira a vídeo aula.
### Principais Pacotes e Funções do React
#### React Router DOM (Navegação):
Permite mapear URLs do navegador para componentes específicos, criando a sensação de múltiplas páginas dentro de uma única aplicação (Single Page Application - SPA). Componentes como `<BrowserRouter>, <Routes> e <Route>` gerenciam a transição e o estado da URL.

#### O useState
É o hook mais básico para adicionar estado local a um componente funcional. Ele retorna um array com o valor atual do estado e uma função para atualizá-lo. A chamada dessa função dispara a re-renderização do componente.
Exemplo:
```
// [valor, setValor]
const [nome, setNome] = useState('Visitante'); 
// Quando setNome é chamado, o componente re-renderiza com o novo valor.
```

#### Renderização Condicional
Permite que o React retorne diferentes elementos com base em uma condição (if/else). É fundamental para exibir o estado da aplicação (ex: mostrando um spinner de "Carregando" ou o conteúdo final). Como utilizar:

* Operador Ternário (? :): Ideal para escolher entre dois caminhos.
```
// Se a busca terminou, mostra o resultado, senão, mostra "Buscando..."
{buscaConcluida ? <ResultadoDados /> : <p>Buscando...</p>}
```
* Operador Lógico AND (&&): Ideal para renderizar um bloco de código opcional ou uma notificação.
```
// Só renderiza o alerta se for admin
{usuario.role === 'admin' && <AlertaAdmin />}
```

### O useEffect e as Requisições
O useEffect sincroniza um componente com um sistema externo, ideal para situações como buscar dados em API, gerenciar eventos do navegador (assinaturas) ou atualizar manualmente o DOM. É o lugar onde você executa operações com efeitos colaterais (side effects). O array de dependências ([]) garante que o efeito não rode infinitamente.

#### Axios e Fetch
São as ferramentas para fazer chamadas assíncronas (via `async/await ou .then()`).
O `fetch` é nativo, mas exige duas chamadas .then() para converter a resposta para JSON.
Já o `axios` é popularmente usado por simplificar o processo (já converte para JSON automaticamente) e oferecer recursos como interceptors (para adicionar tokens de autenticação a todas as requisições). Essa será nossa opção mais importante na comunicação com o backend.

Como usar:
```
useEffect(() => {
  // Funções assíncronas devem ser criadas dentro do useEffect
  const buscar = async () => { /* lógica de fetch/axios */ };
  buscar();
}, []); // Rodará uma vez, no momento que o componente é montado.
```

## Vídeo-aulas: 
* [Parte 1: Apresentação e instalações básicas do Nodejs e pnpm](https://youtu.be/PjX-KAyk-uI)
* [PArte 2: Configuração do projeto React + TypeScript usando Vite e pnpm](https://youtu.be/-W-KmTOwJ2k)
* [PArte 3: Mostrando estrutura típica de um projeto React e mostrando exemplos de código](https://youtu.be/3CsRJ7urYEM)

# Tecnologias Back-End

## Tutorial: Django + Django REST Framework

Tutorial contendo o material mínimo necessário para iniciar o desenvolvimento com **Django** e **Django REST Framework (DRF)**.

### Sumário

- [1. Preparação do Ambiente de Trabalho]  
- [2. Exemplos (How To)]
  - [2.1 Hello World]
  - [2.2 Persistência (Banco de Dados)]
  - [2.3 API REST com DRF]
  - [2.4 Integração com API Externa]
- [3. Execução e Testes Locais]  
- [4. Boas Práticas de Segurança e Configuração] 
- [5. Deploy (Resumo)]  
- [7. Materiais de Apoio]  
- [8. Observações Finais]

### 1. Preparação do Ambiente de Trabalho

#### Requisitos mínimos
- Python 3.10 ou superior.  
- Git (repositório para controle de versão).  
- Editor de código (VS Code, PyCharm, etc.).  

#### Criar e ativar ambiente virtual
```bash
python -m venv venv
# Linux / macOS
source venv/bin/activate
# Windows (PowerShell)
venv\Scripts\Activate.ps1
# Windows (cmd)
venv\Scripts\activate.bat
```

#### Instalar dependências principais
```bash
pip install --upgrade pip
pip install django djangorestframework requests
```

Gerar arquivo de dependências:
```bash
pip freeze > requirements.txt
```

#### Criar projeto e aplicativo base

```bash
django-admin startproject myproject
cd myproject
python manage.py startapp core
```

#### Ajustes iniciais em `settings.py`
Adicionar apps instalados:
```python
INSTALLED_APPS = [
    # apps Django padrão...
    'rest_framework',
    'core',
]
```

Configurar fuso horário, linguagem e outras o padrão é suficiente para desenvolvimento local. Banco de dados padrão: SQLite (adequado para desenvolvimento).

### Executar migrações iniciais e servidor
```bash
python manage.py migrate
python manage.py runserver
```

Acessar: `http://127.0.0.1:8000/` — tela inicial do Django confirma ambiente.

---

### 2. Exemplos (How To)

#### 2.1 Hello World
Criar rota simples que retorna JSON.

**Arquivo:** `core/views.py`
```python
from django.http import JsonResponse

def hello_world(request):
    return JsonResponse({"message": "Hello, World!"})
```

**Arquivo:** `myproject/urls.py`
```python
from django.contrib import admin
from django.urls import path
from core.views import hello_world

urlpatterns = [
    path('admin/', admin.site.urls),
    path('hello/', hello_world),
]
```

Acessar: `http://127.0.0.1:8000/hello/`

---

#### 2.2 Persistência (Banco de Dados)

**Definição do modelo:** `core/models.py`
```python
from django.db import models

class Task(models.Model):
    title = models.CharField(max_length=100)
    completed = models.BooleanField(default=False)
    created_at = models.DateTimeField(auto_now_add=True)

    def __str__(self):
        return self.title
```

Registrar no admin (opcional): `core/admin.py`
```python
from django.contrib import admin
from .models import Task

admin.site.register(Task)
```

Executar migrações:
```bash
python manage.py makemigrations
python manage.py migrate
```

Criar superuser (para acessar admin):
```bash
python manage.py createsuperuser
```

Testar via shell:
```bash
python manage.py shell
```
```python
from core.models import Task
Task.objects.create(title="Exemplo", completed=False)
Task.objects.all()
```

---

#### 2.3 API REST com DRF

**Serializer:** `core/serializers.py`
```python
from rest_framework import serializers
from .models import Task

class TaskSerializer(serializers.ModelSerializer):
    class Meta:
        model = Task
        fields = '__all__'
```

**Views (ViewSet):** `core/views.py` (com DRF)
```python
from rest_framework import viewsets
from .models import Task
from .serializers import TaskSerializer

class TaskViewSet(viewsets.ModelViewSet):
    queryset = Task.objects.all()
    serializer_class = TaskSerializer
```

**Rotas:** `myproject/urls.py`
```python
from django.contrib import admin
from django.urls import path, include
from rest_framework.routers import DefaultRouter
from core.views import TaskViewSet

router = DefaultRouter()
router.register(r'tasks', TaskViewSet, basename='task')

urlpatterns = [
    path('admin/', admin.site.urls),
    path('api/', include(router.urls)),
]
```

**Exemplos de requisições (curl)**

- GET lista:
```bash
curl -X GET http://127.0.0.1:8000/api/tasks/
```

- POST criar:
```bash
curl -X POST http://127.0.0.1:8000/api/tasks/ -H "Content-Type: application/json" -d '{"title":"Nova tarefa","completed":false}'
```

Adicionar paginação, filtros e permissões conforme necessidade via configurações do DRF.

---

#### 2.4 Integração com API Externa

Exemplo: consumir OpenWeatherMap. Chave de API armazenada em variáveis de ambiente é prática recomendada.

Instalar `requests` (já incluído nas dependências acima).

**Exemplo de view:** `core/views.py`
```python
import os
import requests
from django.http import JsonResponse
from django.conf import settings

def get_weather(request):
    city = request.GET.get('city', 'Teresina')
    api_key = os.getenv('OPENWEATHER_API_KEY')  # configurar variável de ambiente
    if not api_key:
        return JsonResponse({"error": "API key não configurada"}, status=500)

    url = "https://api.openweathermap.org/data/2.5/weather"
    params = {"q": city, "appid": api_key, "units": "metric", "lang": "pt_br"}

    resp = requests.get(url, params=params, timeout=5)
    if resp.status_code != 200:
        return JsonResponse({"error": "Falha na API externa", "status_code": resp.status_code}, status=502)

    data = resp.json()
    result = {
        "city": city,
        "temperature": data.get("main", {}).get("temp"),
        "description": data.get("weather", [{}])[0].get("description")
    }
    return JsonResponse(result)
```

Adicionar rota:
```python
# em myproject/urls.py
from core.views import get_weather

urlpatterns += [
    path('weather/', get_weather),
]
```

Teste: `http://127.0.0.1:8000/weather/?city=Teresina`

---

### 3. Execução e Testes Locais

- Executar servidor local:
```bash
python manage.py runserver
```

- Testes automatizados (estrutura básica):
Criar `tests.py` em `core` e executar:
```bash
python manage.py test
```

- Ver logs e mensagens de erro no terminal durante execução.

---

### 4. Boas Práticas de Segurança e Configuração

- Variáveis sensíveis (SECRET_KEY, API keys, credenciais) devem residir em variáveis de ambiente. Não commitar em repositório.  
- Arquivo `.env` pode ser utilizado em conjunto com `python-dotenv`, mas não deve ser versionado.  
- `DEBUG = False` em produção.  
- Configurar `ALLOWED_HOSTS` adequadamente.  
- Utilizar HTTPS em produção, configurar cabeçalhos de segurança (HSTS, X-Frame-Options, X-Content-Type-Options).

---

### 5. Deploy (Resumo)

- Dockerizar aplicação (Dockerfile + docker-compose) para consistência entre ambientes.  
- Plataformas recomendadas para deploy rápido: Railway, Render, Heroku (avisar sobre limitações de plano gratuito), VPS (DigitalOcean, Linode) para controle total.  
- Configurar banco de dados de produção (PostgreSQL recomendado).  
- Automatizar deploy com CI/CD quando aplicável (GitHub Actions, GitLab CI).

---


### 6. Materiais de Apoio

- Documentação Django: https://docs.djangoproject.com/  
- Django REST Framework: https://www.django-rest-framework.org/  
- OpenWeatherMap: https://openweathermap.org/api  
- Deploy com Railway: https://railway.app/  
- Guia de boas práticas Django: https://docs.djangoproject.com/en/stable/howto/deployment/

---

### 7. Observações Finais

Este documento concentra o conteúdo mínimo necessário para iniciar o desenvolvimento com Django + DRF. Complementos (autenticação, permissões avançadas, testes mais robustos, CI/CD, monitoramento) devem ser adicionados conforme definição do escopo do projeto.

---


# Tecnologias de Banco de Dados

Videoaula: https://youtu.be/SVWvHxCtmFE

## 1 - Preparação do Ambiente de Trabalho

## 1.1 - Instalação do PostgreSQL
O primeiro passo é instalar o servidor do PostgreSQL. A maneira mais fácil é usar os instaladores oficiais, que já incluem o servidor e ferramentas essenciais como o pgAdmin.

Passo a passo para instalação no Windows:

1. Acesse o link de download e baixe o instalador para Windows.

2. Execute o instalador. Prossiga com as opções padrão.

3. Em um determinado ponto, o instalador solicitará que você defina uma senha para o superusuário postgres. Anote ela, pois é muito importante. Você precisará dela para tudo.

4. Ao final, o instalador oferecerá a opção de executar o "Stack Builder" para instalar componentes adicionais. Você pode desmarcar esta opção por enquanto.

### 1.2 - Conexaõ com o pgAdmin

pgAdmin é a ferramenta de administração visual mais popular para o PostgreSQL. Ele já vem incluso no instalador do Windows.

1. Abra o pgAdmin 4. Ele pode abrir em uma nova aba do seu navegador.
2. Na primeira vez, ele pedirá para você definir uma "Master Password". Essa senha é apenas para proteger as senhas de banco de dados que você salvará dentro do pgAdmin, não é a senha do seu banco de dados.


## 2 - Exemplo de uso

Vamos criar um pequeno banco de dados para um gerenciador de tarefas (to-do list). Usaremos a ferramenta de query do pgAdmin (clique no servidor > postgres > clique no ícone de query tool, que parece um terminal com um raio).

### Criando banco de dados
Primeiro, criaremos um novo banco de dados para nosso projeto:

    CREATE DATABASE tarefas_db

Esse comando acima cria um novo banco chamado 'tarefas_db', execute o e reinicie o pgAdmin para que ele mostre esse novo banco, ou vá em databases e refresh.

### Criando a tabela de tarefas
Dentro de 'tarefas_db' iremos criar uma tabela que armazenará os itens da nossa lista:

    CREATE TABLE tarefas (
        id SERIAL PRIMARY KEY,
        titulo VARCHAR(255) NOT NULL,
        descricao TEXT,
        concluida BOOLEAN DEFAULT false,
        data_criacao TIMESTAMP DEFAULT NOW()
    );

**Termos e seus significados**

| Conceito | Descrição |
| :--- | :--- |
| `Primary key` | Significa que esta coluna identifica unicamente cada linha da tabela |
| `NOT NULL` | Marcador que impede que o campo seja deixado em branco |
| `Default` | Valor padrão do campo.(No exemplo acima, se não for explicitamente modificado, todas as novas linhas assumem 'concluida' como 'false'.) |

**Tipos em postgree**

| Tipo | Descrição |
| :--- | :--- |
| `Serial` | é um tipo especial do Postgres que cria um nunmero inteiro que se auto incrementa |
| `VARCHAR(255)`| armazena texto com um limite de 255 caracteres. Ideal para títulos. |
| `TEXT` | Armazena textos de comprimento variável e sem limite prático. |
| `BOOLEAN` | armazena valores verdadeiros ('true') ou falsos ('false'). |
| `TIMESTAMP` | armazena data e hora |

### Inserindo dados
Agora iremos adicionar algumas tarefas à nossa tabela usando o comando 'INSERT'

    INSERT INTO tarefas (titulo, descricao) VALUES
    ('Aprender SQL Básico', 'Estudar os comandos SELECT, INSERT, UPDATE e DELETE.'),
    ('Configurar Ambiente de Desenvolvimento', 'Instalar o PostgreSQL e o pgAdmin na minha máquina.'),
    ('Ler a documentação do projeto', 'Entender a arquitetura e os requisitos iniciais.');

Esse código insere três novas tarefas na tabela `tarefas`.
Especificamos as colunas que quereremos prencher e depois os valores de cada uma.

### Consultando dados

Para ver os dados que inserimos, usamos o comando SELECT.

    SELECT * FROM tarefas;

Esse comando seleciona TODAS as colunas (*) da tabela `tarefas`.

### Atualizando dados
Supondo que concluimos a tarefa de configurar o ambiente e precisamos atualizar seu status

    UPDATE tarefas
    SET concluida = true 
    WHERE id = 2;


  Esse código atualiza a tabela tarefas e define a coluna `concluida` como `true`. Note que é **extremamente importante usar o** `WHERE`, pois ele seleciona a linha. Sem o `WHERE` todas as linhas da coluna `concluida` seriam marcadas com `true`.

### Exluindo dados
Iremos remover uma tarefa que não é mais necessária:

    DELETE FROM tarefas
    WHERE id = 3;

## 3 - Exemplo de comunicação com servidor

Um banco de dados é útil apenas quando conseguimos nos comunicar com ele para salvar e ler dados. Existem bibliotecas especificas da linguagem de programação que fazem essa comunicação, são chamados de "driver" ou "connector"
Em nosso exemplo estaremos utilizando o `psycopg2`, driver PostgreSQL mais popular para python.

Antes de começarmos, será necessário fazer o download do Python, que pode ser encontrado aqui: https://www.python.org/downloads/

Após instalar o python, é hora de prosseguir com a instalação do conector, basta digitar no terminal:

    pip install psycopg2-binary

Depois de instalar o conector, podemos escrever um programa simples em Python para nos comunicar com o PostgreSQL.

import psycopg2
import os


Aqui importamos a biblioteca psycopg2, que faz a conexão com o PostgreSQL, e os, que pode ser usada para ler variáveis de ambiente.

DB_NAME = "tarefas_db"
DB_USER = "postgres"
DB_PASS = "sua_senha_segura"
DB_HOST = "localhost"
DB_PORT = "5432"


Essas variáveis guardam os dados de conexão com o banco: nome do banco, usuário, senha, host e porta.

def main():
    conn = None
    try:


Definimos a função principal e usamos try para capturar possíveis erros.

        conn = psycopg2.connect(
            dbname=DB_NAME,
            user=DB_USER,
            password=DB_PASS,
            host=DB_HOST,
            port=DB_PORT
        )
        print("Conexão com o PostgreSQL bem-sucedida!")


Aqui abrimos a conexão com o banco de dados. Se funcionar, mostramos uma mensagem confirmando.

        cur = conn.cursor()


Criamos um cursor, que é usado para enviar comandos SQL ao banco.

        print("\n--- Tarefas Atuais ---")
        cur.execute("SELECT id, titulo, concluida FROM tarefas ORDER BY id;")
        for record in cur.fetchall():
            print(f"ID: {record[0]}, Título: {record[1]}, Concluída: {record[2]}")


Com o cursor, executamos uma consulta que busca todas as tarefas e imprimimos os resultados.

        print("\n--- Inserindo nova tarefa ---")
        nova_tarefa_titulo = "Escrever código de exemplo"
        nova_tarefa_descricao = "Criar um script Python para conectar ao Postgres."
        cur.execute(
            "INSERT INTO tarefas (titulo, descricao) VALUES (%s, %s);",
            (nova_tarefa_titulo, nova_tarefa_descricao)
        )
        conn.commit()
        print("Nova tarefa inserida com sucesso!")


Aqui inserimos uma nova tarefa usando parâmetros seguros (%s) e confirmamos a operação com commit().

        cur.close()


Fechamos o cursor após terminar as operações.

    except Exception as e:
        print(f"Ocorreu um erro: {e}")
    finally:
        if conn is not None:
            conn.close()
            print("\nConexão com o PostgreSQL fechada.")


Se acontecer algum erro, mostramos a mensagem. No finally, garantimos que a conexão seja fechada sempre.

    if __name__ == "__main__":
        main()


Por fim, chamamos a função principal para executar o programa.

Programa completo:
[Exemplo_postgre.py](https://github.com/user-attachments/files/22541462/Exemplo_postgre.py)

## 4 - Conclusão

Com isso, vimos todo o processo necessário para trabalhar com o PostgreSQL em um projeto: desde a instalação do servidor e do pgAdmin, passando pela criação de banco de dados, tabelas e comandos básicos em SQL, até a comunicação prática entre uma aplicação Python e o banco utilizando o psycopg2.


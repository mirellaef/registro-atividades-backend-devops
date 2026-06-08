**Registro de Atividades — Backend**

Projeto backend para gerenciar e registrar atividades. Fornece endpoints para autenticação, gerenciamento de usuários e upload de arquivos.

**Visão Geral**
- **Linguagem:** Python
- **Framework:** FastAPI (uso via `uvicorn`)
- **Banco de dados:** configurável via `database.py`

**Principais Arquivos**
- **Código:** [main.py](main.py), [auth.py](auth.py), [users.py](users.py), [models.py](models.py), [schemas.py](schemas.py)
- **Configuração/execução:** [manage.py](manage.py), [Dockerfile](Dockerfile), [docker-compose.yml](docker-compose.yml)
- **Dependências:** [requirements.txt](requirements.txt), [pyproject.toml](pyproject.toml)
- **Uploads e mídia:** `media/` (ex.: [media/images](media/images))
- **Testes:** [tests/test_basic.py](tests/test_basic.py)

**Recursos**
- Autenticação e autorização (em `auth.py`)
- Endpoints para CRUD de usuários (`users.py`)
- Upload de arquivos (`uploader.py`)
- Configuração simples para rodar localmente ou via Docker

**Requisitos**
- Python 3.10+ recomendado
- Docker (opcional)

**Instalação (local)**
1. Criar e ativar um ambiente virtual:

	- Windows:
	  ```powershell
	  python -m venv .venv
	  .\.venv\Scripts\Activate.ps1
	  ```
	- Unix/macOS:
	  ```bash
	  python -m venv .venv
	  source .venv/bin/activate
	  ```

2. Instalar dependências:

	```bash
	pip install -r requirements.txt
	```

3. Configurar variáveis de ambiente (exemplos):

	- `DATABASE_URL` — URL de conexão com o banco
	- `SECRET_KEY` — chave para segurança/autenticação

	Você pode exportar essas variáveis no seu ambiente ou usar um gerenciador de variáveis.

**Executando o projeto (desenvolvimento)**

```bash
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

Abra http://127.0.0.1:8000 para acessar a API. Se estiver usando rotas automáticas do FastAPI, a documentação interativa estará em `/docs`.

**Executando com Docker**

1. Construir e subir containers:

```bash
docker compose up --build
```

2. Os serviços e configurações estão em [docker-compose.yml](docker-compose.yml) e [Dockerfile](Dockerfile).

**Testes**

Executar testes com `pytest`:

```bash
pytest
```

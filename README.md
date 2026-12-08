# Meu Financeiro

Sistema web de gestão financeira pessoal desenvolvido como projeto final da disciplina C216 – Sistemas Distribuídos, do Inatel.

O objetivo é permitir que o usuário organize suas finanças, acompanhe receitas e despesas, gerencie categorias e visualize seu saldo de forma simples e centralizada.

## Funcionalidades

- Cadastro, consulta, edição e exclusão de transações financeiras.
- Cadastro, consulta, edição e exclusão de categorias.
- Associação de transações às respectivas categorias.
- Identificação de receitas e despesas.
- Dashboard com resumo de receitas, despesas e saldo.
- Persistência dos dados em banco de dados PostgreSQL.

## Tecnologias utilizadas

**Backend**
- Python 3.13
- FastAPI
- SQLAlchemy
- Alembic
- Poetry
- Pydantic

**Frontend**
- React
- JavaScript
- Vite
- Biome

**Banco de dados**
- PostgreSQL 16

**Testes e qualidade**
- Pytest
- Vitest
- Testing Library
- Playwright
- Ruff

**Infraestrutura**
- Docker
- Docker Compose
- GitHub Actions

## Estrutura do projeto

```text
projeto-final-c216/
├── backend/
│   ├── app/
│   │   ├── core/
│   │   ├── database/
│   │   ├── models/
│   │   ├── repositories/
│   │   ├── routers/
│   │   ├── schemas/
│   │   ├── services/
│   │   └── main.py
│   ├── migrations/
│   │   └── versions/
│   ├── tests/
│   ├── Dockerfile
│   ├── pyproject.toml
│   └── alembic.ini
├── frontend/
│   ├── e2e/
│   ├── src/
│   │   ├── components/
│   │   ├── services/
│   │   └── test/
│   ├── Dockerfile
│   ├── package.json
│   └── playwright.config.js
├── .github/
│   └── workflows/
│       └── ci.yml
├── .env.example
├── docker-compose.yml
├── Makefile
└── README.md
```

## Pré-requisitos

- Git
- Docker
- Docker Compose
- Python 3.13 ou superior
- Poetry
- Node.js e npm

Python, Poetry e Node.js são necessários para executar os testes e comandos de desenvolvimento localmente.

## Configuração

O projeto possui arquivos `.env.example` com exemplos de variáveis de ambiente.

Antes de executar a aplicação, confira os arquivos de configuração e ajuste as variáveis necessárias conforme o ambiente.

Não adicione senhas ou informações sensíveis ao repositório.

## Como executar

Na raiz do projeto, execute:

```bash
docker-compose up -d --build
```

Esse comando constrói as imagens e inicia os serviços da aplicação: frontend, backend e banco de dados PostgreSQL.

Para verificar os containers:

```bash
docker-compose ps
```

Após a inicialização, acesse:

- **Frontend:** http://localhost:5173
- **Backend:** http://localhost:8000
- **Documentação da API (Swagger):** http://localhost:8000/docs

Para verificar a disponibilidade do backend:

```text
http://localhost:8000/health
```

O endpoint retorna o status da API.

Para encerrar os serviços:

```bash
docker-compose down
```

## Banco de dados e migrations

O banco de dados utilizado é o PostgreSQL, e as migrations são gerenciadas pelo Alembic.

A inicialização do backend pelo Docker executa a atualização das migrations antes de iniciar a aplicação.

Caso seja necessário aplicar as migrations manualmente, execute na pasta `backend`:

```bash
poetry run alembic upgrade head
```

## Testes

### Backend

Na pasta `backend`, instale as dependências:

```bash
poetry install
```

Execute os testes:

```bash
poetry run pytest
```

### Frontend

Na pasta `frontend`, instale as dependências:

```bash
npm install
```

Execute os testes:

```bash
npm run test
```

Os testes do frontend utilizam Vitest e Testing Library.

### Testes E2E

Com a aplicação e o banco de dados disponíveis, execute na pasta `frontend`:

```bash
npm run test:e2e
```

Os testes E2E utilizam Playwright para verificar o comportamento da aplicação em um navegador, incluindo operações com a API e persistência dos dados.

### Resultados dos testes validados

- Frontend: 18 testes aprovados.
- E2E: 1 teste aprovado, verificando o cadastro de uma despesa e sua persistência.
- Backend: execução pendente de validação do ambiente de dependências.

## Makefile

O projeto possui um Makefile com comandos para facilitar as tarefas de desenvolvimento.

| Comando | Descrição |
|---|---|
| `make up` | Inicia os containers |
| `make down` | Encerra os containers |
| `make logs` | Exibe os logs |
| `make restart` | Reinicia os containers |
| `make test` | Executa os testes do backend e frontend |
| `make test-backend` | Executa os testes do backend |
| `make test-frontend` | Executa os testes do frontend |
| `make test-e2e` | Executa os testes E2E |
| `make lint` | Executa verificações de qualidade |
| `make format` | Verifica a formatação do backend |
| `make build` | Constrói as imagens Docker |
| `make migrate` | Aplica as migrations do banco |

## Integração contínua

O projeto possui configuração de integração contínua com GitHub Actions, definida no arquivo `.github/workflows/ci.yml`.

O workflow contempla etapas de verificação de qualidade e execução de testes automatizados do backend e frontend, além de uma etapa destinada aos testes E2E.

A execução completa do workflow deve ser conferida na aba **Actions** do GitHub.

## Demonstração

**Vídeo de demonstração:** adicionar o link após a gravação.

O vídeo apresentará a aplicação, sua execução com Docker Compose, as funcionalidades principais e a execução dos testes.

## Disciplina

Projeto final da disciplina C216 – Sistemas Distribuídos.

Instituto Nacional de Telecomunicações (Inatel).

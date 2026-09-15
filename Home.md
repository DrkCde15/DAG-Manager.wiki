# 🎛️ DAG Manager

> **Painel full-stack para monitorar e gerenciar DAGs em múltiplas instâncias Apache Airflow.**

O **DAG Manager** permite centralizar o monitoramento de todas as suas instâncias Airflow em um único dashboard, com sincronização automática, autenticação por sessão e deploy via Docker/Podman.

| | |
|---|---|
| 🐍 **Stack** | Python 3.12, FastAPI, Streamlit |
| 🗄️ **Banco** | SQLite (local) / PostgreSQL (produção) |
| 🔄 **Sync** | APScheduler (a cada 5 min) |
| 🐳 **Deploy** | Docker / Podman |
| 📡 **API** | REST (FastAPI + Swagger) |

---

## 🚀 Getting Started

### Pré-requisitos

- Python 3.12+
- Docker/Podman (opcional, para deploy containerizado)

### Instalação Local

```bash
# Backend
cd backend
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

# Frontend
cd ../frontend
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

### Executar

```bash
# Backend (porta 8000)
cd backend
uvicorn app.main:app --reload --port 8000

# Frontend (porta 8501)
cd frontend
streamlit run app.py
```

### Docker Compose

```bash
docker compose up --build
```

| Serviço | URL |
|---------|-----|
| 📡 FastAPI | `http://localhost:8000` |
| 📚 Swagger Docs | `http://localhost:8000/docs` |
| 🖥️ Streamlit Dashboard | `http://localhost:8501` |

---

## 🏗️ Architecture

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│  Streamlit UI   │────▶│   FastAPI API    │────▶│  SQLite / PG    │
│   (port 8501)   │     │   (port 8000)    │     │                 │
└─────────────────┘     └────────┬────────┘     └─────────────────┘
                                 │
                                 ▼
                        ┌─────────────────┐
                        │  Airflow REST   │
                        │  API (múltiplas  │
                        │  instâncias)     │
                        └─────────────────┘
```

### Componentes

| Componente | Função |
|------------|--------|
| **FastAPI** | API REST + job de sync automático |
| **Streamlit** | Dashboard interativo (4 abas) |
| **AirflowClient** | Cliente HTTP para Airflow REST API |
| **SyncService** | Sincronização periódica de DAGs |
| **APScheduler** | Agendamento automático do sync |

---

## 📡 API Reference

### Instâncias

| Método | Rota | Descrição |
|--------|------|-----------|
| `GET` | `/instances/` | Listar todas as instâncias |
| `POST` | `/instances/` | Criar instância |
| `GET` | `/instances/{id}` | Obter instância |
| `PUT` | `/instances/{id}` | Atualizar instância |
| `DELETE` | `/instances/{id}` | Deletar instância |
| `POST` | `/instances/{id}/sync` | Sincronizar instância específica |
| `POST` | `/instances/sync-all` | Sincronizar todas |
| `GET` | `/instances/{id}/health` | Health check |

### DAGs

| Método | Rota | Descrição |
|--------|------|-----------|
| `GET` | `/dags/` | Listar DAGs (filtros: instance_id, is_paused, search) |
| `POST` | `/dags/{id}/trigger` | Disparar DAG |
| `PUT` | `/dags/{id}/pause` | Pausar/retomar DAG |
| `GET` | `/dags/{id}/runs` | Listar execuções |
| `GET` | `/dags/{id}/runs/{run_id}/logs` | Obter logs |
| `GET` | `/dags/{id}/runs/{run_id}/tasks` | Obter tasks |
| `GET` | `/dags/stats/summary` | Estatísticas |

### Dashboard

| Método | Rota | Descrição |
|--------|------|-----------|
| `GET` | `/dashboard/summary` | Métricas consolidadas |
| `GET` | `/dashboard/health` | Saúde das instâncias |

---

## 🗄️ Database Schema

### Tabelas

#### `airflow_instances`
| Coluna | Tipo | Descrição |
|--------|------|-----------|
| id | INTEGER PK | ID único |
| name | VARCHAR | Nome da instância |
| url | VARCHAR | URL do Airflow |
| username | VARCHAR | Usuário |
| password | VARCHAR | Senha (criptografada) |
| status | VARCHAR | active / inactive / error |
| airflow_version | VARCHAR | Versão do Airflow |
| last_sync | DATETIME | Última sincronização |
| created_at | DATETIME | Data de criação |
| updated_at | DATETIME | Última atualização |

#### `dags`
| Coluna | Tipo | Descrição |
|--------|------|-----------|
| id | INTEGER PK | ID único |
| dag_id | VARCHAR | ID da DAG no Airflow |
| instance_id | INTEGER FK | Referência à instância |
| description | TEXT | Descrição |
| is_active | BOOLEAN | Ativa? |
| is_paused | BOOLEAN | Pausada? |
| schedule_interval | VARCHAR | Intervalo de agendamento |
| last_parsed_time | DATETIME | Último parse |

#### `dag_runs`
| Coluna | Tipo | Descrição |
|--------|------|-----------|
| id | INTEGER PK | ID único |
| dag_id | INTEGER FK | Referência à DAG |
| run_id | VARCHAR | ID da execução |
| state | VARCHAR | running / success / failed / queued |
| execution_date | DATETIME | Data de execução |
| start_date | DATETIME | Início |
| end_date | DATETIME | Fim |
| run_type | VARCHAR | Tipo da execução |

---

## ⚙️ Configuration

### Variáveis de Ambiente

```bash
# .env
DATABASE_URL=postgresql://user:password@localhost:5432/dagmanager
SYNC_INTERVAL_MINUTES=5
```

### Defaults

| Variável | Default | Descrição |
|----------|---------|-----------|
| `DATABASE_URL` | `sqlite+aiosqlite:///./dagmanager.db` | URL do banco |
| `SYNC_INTERVAL_MINUTES` | `5` | Intervalo de sync |
| `API_TITLE` | `DAG Manager API` | Título da API |
| `API_VERSION` | `0.1.0` | Versão da API |

---

## 🧪 Tests

```bash
# Backend
cd backend
pytest tests/ -v

# Frontend
cd frontend
pytest tests/ -v
```

---

## 📁 Estrutura do Projeto

```
dag-manager/
├── 📄 .env.example
├── 🐳 docker-compose.yml
├── 📦 backend/
│   ├── 🐳 Dockerfile
│   ├── 🗄️ dagmanager.db
│   └── 📁 app/
│       ├── 🚀 main.py
│       ├── ⚙️ config.py
│       ├── 🗄️ database.py
│       ├── 📦 models/
│       ├── 📋 schemas/
│       ├── 📡 routers/
│       └── 🔧 services/
└── 🖥️ frontend/
    ├── 🐳 Dockerfile
    └── 🎨 app.py
```

---

## 🤝 Contributing

1. Fork o projeto
2. Crie uma branch (`git checkout -b feature/nova-feature`)
3. Faça suas alterações
4. Rode os testes
5. Commit (`git commit -m 'Adiciona nova feature'`)
6. Push (`git push origin feature/nova-feature`)
7. Abra um Pull Request
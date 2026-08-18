# Contexto — Self-host do Dify na VPS Hostinger (Kepha)

> Documento de handoff. Escrito ao fim de uma sessão do Claude Code que rodou num
> container remoto efêmero. Serve para retomar o trabalho numa sessão local sem
> perder o que já foi analisado. Última atualização: 2026-08-18.

---

## 1. Objetivo do trabalho

Subir uma instância self-hosted do Dify numa VPS Hostinger da Kepha Venture Builder.
Nesta primeira sessão foi feita **apenas análise** — nenhuma alteração de código no
produto. O que existe de artefato é este documento.

Estado: **aguardando três decisões** (ver seção 8) para montar o kit de deploy.

---

## 2. Estado do repositório

| Item | Valor |
|---|---|
| Remote | `https://github.com/Kepha-Venture-Builder/dify` |
| Branch de trabalho | `claude/project-architecture-selfhost-ysxx3q` |
| Commit base | `b064a13a` (`refactor(web): remove legacy embedded API docs (#40929)`) |
| Versão do produto | **1.16.1** (`api/pyproject.toml`, tags das imagens Docker) |
| Divergência do upstream | **Nenhuma.** O fork é espelho exato de `langgenius/dify` — zero commits customizados. |
| Tamanho | 162 MB total, 37 MB de `.git` |

**Consequência prática:** como não há customização, dá para usar as **imagens oficiais**
`langgenius/dify-api:1.16.1`, `dify-web:1.16.1`, `dify-agent-backend:1.16.1`,
`dify-agent-local-sandbox:1.16.1` e `dify-plugin-daemon:0.6.10-local` sem buildar nada.
Só é necessário buildar se/quando a Kepha customizar o código.

---

## 3. Como clonar

### Máquina local
```bash
git clone git@github.com:Kepha-Venture-Builder/dify.git     # ou HTTPS + PAT
cd dify
git fetch origin claude/project-architecture-selfhost-ysxx3q
git checkout claude/project-architecture-selfhost-ysxx3q
```

### VPS (não precisa do histórico; na prática só a pasta `docker/` importa)
```bash
git clone --depth 1 --branch claude/project-architecture-selfhost-ysxx3q \
  https://github.com/Kepha-Venture-Builder/dify.git /opt/dify
cd /opt/dify/docker
```

### Pré-requisitos na VPS (Ubuntu 22.04 / 24.04)
```bash
# Docker + Compose v2 (precisa ser >= 2.24)
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER && newgrp docker
docker compose version

# swap — essencial com 8 GB ou menos
sudo fallocate -l 4G /swapfile && sudo chmod 600 /swapfile
sudo mkswap /swapfile && sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab

# firewall
sudo ufw allow 22,80,443/tcp && sudo ufw enable

# conferir recursos
free -h && nproc && df -h /
```

---

## 4. Anatomia do monorepo

| Diretório | O que é |
|---|---|
| `api/` | Backend Flask + Celery (Python 3.12, gerenciado por `uv`). Onde vive o motor. |
| `web/` | Console e web-app (Next.js / React) + `packages/dify-ui` |
| `dify-agent/` | Backend **separado** de agentes (Python: `pydantic-ai` + framework próprio `agenton`) |
| `dify-agent-runtime/` | Runtime em **Go** — `shellctl`, sandbox de shell com Landlock + tmux |
| `docker/` | Compose de deploy (gerado a partir de `docker-compose-template.yaml`) |
| `cli/` | `difyctl` (TypeScript), consome `/openapi/v1` |
| `e2e/`, `sdks/`, `dev/` | Cucumber+Playwright, SDKs de cliente, scripts de dev |

---

## 5. Como o motor de IA funciona (resumo da análise)

### 5.1 Entrada → geradores de app
`api/controllers/` (`console`, `service_api`, `web`, `inner_api`, `trigger`, `mcp`)
→ `services/` → **app generator** em `api/core/app/apps/`. Seis modos:
`completion/`, `chat/`, `agent_chat/` (agente geração 1), `advanced_chat/` (chatflow),
`workflow/`, `pipeline/` (RAG).

### 5.2 Fila interna + streaming SSE
`AppQueueManager` (`api/core/app/apps/base_app_queue_manager.py`) é o eixo: o runner
executa em thread/Celery e **publica eventos** (`QueueTextChunkEvent`, `QueueStopEvent`…)
numa `queue.Queue`; `api/core/app/task_pipeline/` consome e converte em **SSE**. Redis
guarda posse da task e flag de stop — por isso "parar geração" funciona entre processos.

### 5.3 Graph engine externalizado em `graphon`
**Detalhe crítico desta versão:** o engine de grafo e o model-runtime foram extraídos
para a lib PyPI **`graphon==0.7.0`** (ver `api/pyproject.toml`). O repositório contém
apenas o *binding* Dify→graphon:

- `api/core/workflow/workflow_entry.py` — monta `Graph`, `GraphEngine`,
  `GraphRuntimeState`, `VariablePool` e itera os eventos
- `api/core/workflow/node_factory.py` — `DifyNodeFactory`: injeta dependências Dify em
  cada nó (acesso a modelo, `CodeExecutor`, `TokenBufferMemory`, `ssrf_proxy`, file manager)
- **Layers** (interceptadores do engine) em `api/core/app/layers/` e
  `api/core/app/workflow/layers/`: observabilidade, persistência, variáveis de conversa,
  limites de execução, `pause_state`, `suspend`, `timeslice`
- **CommandChannel** (`InMemoryChannel` / `RedisChannel` / `CelerySignalCommandChannel`) —
  comandos externos (stop/pause) para um grafo em execução

Nós disponíveis (`web/app/components/workflow/types.ts`, enum `BlockEnum`): `start`, `llm`,
`knowledge-retrieval`, `question-classifier`, `if-else`, `code`, `template-transform`,
`http-request`, `tool`, `parameter-extractor`, `variable-aggregator`/`assigner`,
`iteration`, `loop`, `document-extractor`, `list-operator`, `answer`/`end`, `agent`,
`agent-v2`, `human-input` (HITL), `datasource`, `knowledge-index`, `trigger-schedule`,
`trigger-webhook`, `trigger-plugin`.

Dados fluem por um **VariablePool** endereçado por *selectors* (`[node_id, variable]`);
o `ResponseStreamFilter` reordena chunks para o formato de stream que a UI espera.

### 5.4 Model runtime = plugin daemon (não há SDK de provedor no `api`)
Nenhuma chamada direta a OpenAI/Anthropic/etc. no backend:

1. `ProviderManager` + `ModelManager` (`api/core/model_manager.py`) resolvem provedor,
   credenciais **por tenant** (criptografadas), quota e **load balancing** entre chaves.
2. A invocação real vai por HTTP ao serviço `plugin_daemon` (Go):
   `api/core/plugin/impl/model.py` → `POST plugin/{tenant_id}/dispatch/llm/invoke`,
   resposta em stream de `LLMResultChunk`.
3. Tipos: `llm`, `text_embedding`, `rerank`, `speech2text`, `tts`, `moderation`.

O daemon baixa plugins do Marketplace (ou pacote local), instala em ambiente Python
isolado e conversa via stdio. **Provedores, ferramentas, datasources, triggers e
estratégias de agente são todos plugins** — o `api` só fala o protocolo.

### 5.5 Agentes: duas gerações convivendo
- **Geração 1** (`api/core/agent/`): `cot_agent_runner.py` (ReAct) e `fc_agent_runner.py`
  (function calling), mais estratégias vindas de plugin.
- **Geração 2** (`agent-v2`): serviço separado **`agent_backend`**, código em `dify-agent/`.
  Usa `pydantic-ai` como camada de LLM e um framework próprio, **`agenton`**
  (`Compositor` + `LayerNode`/`LayerProvider`): a "personalidade" do agente é composta de
  layers com config e *runtime state* serializáveis, permitindo snapshot/retomada de sessão.
  Ferramentas de shell rodam em sandbox real — `dify-agent-runtime` (Go, `shellctl`) com
  **Landlock** restringindo o FS ao `$HOME` do job, ou **E2B** remoto. O egress do sandbox
  passa por Squid dedicado (`agent_ssrf_proxy`) que só libera `agent_backend` e `/files/*`
  da API. O `api` fala com ele via HTTP/SSE autenticado (`AGENT_BACKEND_*`, token JWE).

### 5.6 Ferramentas e MCP
`api/core/tools/`: `builtin_tool`, `plugin_tool`, `custom_tool` (OpenAPI), `mcp_tool`,
`workflow_as_tool`, orquestrados por `tool_engine.py`/`tool_manager.py`. Dify é **cliente
e servidor MCP** (`api/core/mcp/{client,server,auth}`).

### 5.7 RAG
- **Ingestão** — `api/core/indexing_runner.py`: extractor (PDF/PPT/Notion/web) → cleaner →
  splitter (`fixed_text_splitter`, parent-child) → `index_processor` → embedding → vector
  DB + índice de keywords. Roda em Celery.
- **Retrieval** — `api/core/rag/retrieval/dataset_retrieval.py`: semantic / full-text /
  hybrid, multi-dataset com *router* (LLM ou function call), rerank e `data_post_processor`.
- Cada vector DB é pacote do workspace `uv` em `api/providers/vdb/*` (17 opções).

### 5.8 Execução de código e segurança
Nós `code`/`template-transform` **não** executam no processo do `api`: vão para o container
`sandbox` (`langgenius/dify-sandbox`, Go, seccomp), cujo egress é forçado pelo `ssrf_proxy`.
Todo HTTP de saída do backend passa por `api/core/helper/ssrf_proxy`.

### 5.9 Observabilidade e assíncrono
`api/core/ops/` integra Langfuse, LangSmith, Opik, Arize Phoenix, Weave;
`api/extensions/otel/` faz OpenTelemetry. Execuções ficam persistidas (`workflow_run`,
`workflow_node_execution`). Celery worker + beat processam filas por domínio
(`dataset`, `pipeline`, `workflow_*`, `trigger_*`, `mail`, `ops_trace`, `retention`) —
ver `api/docker/entrypoint.sh`.

### 5.10 Fluxo de uma execução
```
HTTP/SSE → controller → service → AppGenerator
        → AppQueueManager (fila + Redis stop/ownership)
        → WorkflowEntry → graphon.GraphEngine (+ Layers)
             ├─ nó LLM      → ModelManager → plugin_daemon → provedor
             ├─ nó Tool     → tool_engine → plugin_daemon / MCP / OpenAPI
             ├─ nó Code     → dify-sandbox
             ├─ nó Knowledge→ retrieval_service → vector DB + rerank
             └─ nó agent-v2 → agent_backend (pydantic-ai) → shellctl/E2B
        → QueueEvents → task_pipeline → SSE para o cliente
                              ↘ persistência (Postgres) + traces (OTel/Langfuse)
```

---

## 6. Deploy via Docker Compose — o que já foi mapeado

### 6.1 Caminho básico
```bash
cd docker
cp .env.example .env
docker compose up -d
# depois: http://SEU_IP/install  → cria o admin
```
O `nginx` (portas 80/443) roteia para `web` e `api`. Migrações rodam no boot do `api`
quando `MIGRATION_ENABLED=true` (`flask upgrade-db`, em `api/docker/entrypoint.sh`).

### 6.2 Organização da configuração
- `docker/.env` = defaults essenciais de startup. Opções avançadas ficam em
  `docker/envs/{core-services,databases,vectorstores,infrastructure}/*.env.example` —
  copiar sem o `.example` quando precisar. **`.env` é lido por último e vence.**
- Serviços são escolhidos por **profiles**:
  `COMPOSE_PROFILES=${VECTOR_STORE:-weaviate},${DB_TYPE:-postgresql},collaboration`.
  Trocar vector store ou banco = mudar `VECTOR_STORE` / `DB_TYPE` no `.env`
  (17 opções em `docker/envs/vectorstores/`). Remover `collaboration` desliga o
  `api_websocket` (edição colaborativa de workflow).
- Existe `docker/dify-env-sync.py` para reconciliar um `.env` customizado com um
  `.env.example` novo em upgrades.

### 6.3 Serviços que sobem no default (16 containers)
`init_permissions`, `api`, `api_websocket`, `worker`, `worker_beat`, `web`,
`db_postgres` (ou `db_mysql`), `redis`, `sandbox`, `plugin_daemon`, `agent_backend`,
`local_sandbox`, `ssrf_proxy`, `agent_ssrf_proxy`, `nginx`, + vector DB escolhido.
Opcional: `certbot` (profile).

### 6.4 ⚠️ Pegadinhas identificadas
1. **Dimensionamento:** o README oficial diz "4 GiB", mas isso é do Dify antigo. Com
   plugin daemon + agent backend + Weaviate o piso real é **8 GB de RAM**; 16 GB se
   houver RAG com indexação pesada.
2. **`agent_backend` e `local_sandbox` não têm `profiles:`** → sempre sobem. E o `api`
   tem `depends_on: agent_backend`. Desligar a stack de agente exige um
   `docker-compose.override.yaml`, não basta mexer em `COMPOSE_PROFILES`.
3. **Segredos de desenvolvimento vêm embutidos no compose** como defaults. Precisam ser
   trocados antes de expor na internet (lista na seção 6.5).
4. **Storage local compartilhado:** `api` e `worker` montam `./volumes/app/storage`. Em
   produção, migrar para `STORAGE_TYPE=s3` ou equivalente.

### 6.5 Checklist obrigatório antes de expor na internet
```bash
# 1) segredos — gerar cada um com: openssl rand -base64 42
SECRET_KEY=                       # sessões, JWT, assinatura de URLs de arquivo
INIT_PASSWORD=                    # senha do setup inicial
DB_PASSWORD= / REDIS_PASSWORD=    # trocar os defaults difyai123456
SANDBOX_API_KEY=
PLUGIN_DAEMON_KEY=
PLUGIN_DIFY_INNER_API_KEY=
DIFY_AGENT_SERVER_SECRET_KEY=     # deriva a chave JWE dos tokens do Agent Stub
DIFY_AGENT_API_TOKEN=
DIFY_AGENT_LOCAL_SANDBOX_AUTH_TOKEN=

# 2) URLs públicas — sem isso, links de arquivo/webhook/embed quebram
CONSOLE_API_URL=https://dify.kepha.com.br
CONSOLE_WEB_URL=https://dify.kepha.com.br
SERVICE_API_URL=https://dify.kepha.com.br
APP_API_URL= / APP_WEB_URL= / FILES_URL=
ENDPOINT_URL_TEMPLATE=https://dify.kepha.com.br/e/{hook_id}
NEXT_PUBLIC_SOCKET_URL=wss://dify.kepha.com.br
TRIGGER_URL=https://dify.kepha.com.br

# 3) HTTPS
NGINX_HTTPS_ENABLED=true   # + certbot (docker/certbot/README.md) ou cert em nginx/ssl
```
Extra: `COOKIE_DOMAIN` no domínio-raiz se web e API ficarem em subdomínios diferentes;
`CELERY_WORKER_AMOUNT` conforme carga; backup de `docker/volumes/` + `pg_dump`.

### 6.6 Upgrade
`git pull` → conferir novas chaves no `.env.example` (usar `dify-env-sync.py`) →
`docker compose pull && docker compose up -d`. Migrações rodam sozinhas.

---

## 7. Caminho alternativo — rodar do código-fonte (dev/customização)
```bash
./dev/setup                 # copia envs e instala deps (uv + pnpm)
./dev/start-docker-compose  # sobe só o middleware: Postgres/Redis/Weaviate
./dev/start-api             # migrações + API (porta 5001)
./dev/start-worker          # Celery
./dev/start-beat            # opcional, agendador
./dev/start-web             # front em http://localhost:3000
```
Equivalente: `make dev-setup` / `make dev-clean`. Comandos backend sempre via
`uv run --project api ...`.

Para buildar imagens do fork:
```bash
make build-api build-web build-sandbox-runtime VERSION=<tag> DOCKER_REGISTRY=<registry>
make push-all VERSION=<tag> DOCKER_REGISTRY=<registry>
# agent_backend não tem target no Makefile:
docker build -f dify-agent/Dockerfile -t <registry>/dify-agent-backend:<tag> dify-agent
```
Lembrar: `graphon` (engine) e `plugin_daemon` são **artefatos externos** — customizar o
engine em si não é possível editando só este repo; sob nosso controle aqui está apenas o
binding em `api/core/workflow/` e as Layers.

---

## 8. Decisões pendentes (bloqueiam a montagem do kit de deploy)

1. **Plano/RAM da VPS Hostinger.** KVM1 (4 GB) exige modo enxuto — desligar
   `agent_backend`/`local_sandbox` via override e usar `pgvector` no lugar do Weaviate.
   KVM2 (8 GB) roda a stack completa com swap. KVM4 (16 GB) dá folga para RAG.
2. **Domínio e HTTPS.** Subdomínio Kepha + Let's Encrypt? Só IP/HTTP para validar?
   Cloudflare Tunnel? Proxy reverso já existente na VPS (conflito nas portas 80/443)?
3. **Escopo do kit a preparar:** script de instalação + `.env` endurecido (gera os 9
   segredos, preenche URLs, valida pré-requisitos); runbook de operação (backup, restore,
   upgrade, troubleshooting); troca de Weaviate por pgvector; hardening extra (fail2ban,
   backup em cron, limites de recurso por container, revisão do SSRF proxy).

---

## 9. Prompt sugerido para abrir a sessão local

> Estou retomando o self-host do Dify na VPS Hostinger da Kepha. Leia
> `docs/kepha-selfhost/CONTEXTO-SESSAO.md` — é o handoff da sessão anterior, com a
> análise da arquitetura e o mapeamento do deploy já feitos. Respostas às decisões
> pendentes da seção 8: (1) VPS = ___ ; (2) domínio/HTTPS = ___ ; (3) escopo do kit = ___.
> Vamos direto para a montagem do kit de deploy.

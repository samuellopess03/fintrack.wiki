# Ambiente local

Guia para rodar o FinTrack completo na sua máquina de desenvolvimento.
Todo o ambiente sobe via Docker Compose — a única dependência que precisa estar instalada localmente é o Docker.

---

## Pré-requisitos

| Ferramenta | Versão mínima | Verificar |
|---|---|---|
| Docker | 24.x | `docker --version` |
| Docker Compose | 2.x (plugin) | `docker compose version` |
| Node.js | 20 LTS | `node --version` |
| npm | 10.x | `npm --version` |
| Git | 2.x | `git --version` |
| gh CLI | 2.x (opcional) | `gh --version` |

> **Node.js e npm** só são necessários para rodar os scripts de banco (`db:migrate`, `db:seed`) e os testes localmente fora do Docker. O app em si roda inteiro dentro de containers.

---

## Primeiro boot

```bash
# 1. Clonar o repositório
git clone https://github.com/scalecraft-systems/fintrack.git
cd fintrack

# 2. Copiar e revisar as variáveis de ambiente
cp .env.example .env
# Edite o .env se necessário — os valores padrão funcionam para desenvolvimento local

# 3. Instalar dependências (necessário para os scripts de banco)
npm install

# 4. Subir todos os serviços
docker compose up -d

# 5. Aguardar os serviços ficarem saudáveis (30–60 segundos)
docker compose ps
# Todos devem estar com status "healthy" ou "running"

# 6. Aplicar as migrations do banco
npm run db:migrate

# 7. Popular com dados iniciais (categorias padrão + usuário de dev)
npm run db:seed
```

---

## Serviços e portas

Após o `docker compose up -d`, os seguintes serviços estarão disponíveis:

| Serviço | URL | Credenciais |
|---|---|---|
| **Frontend** | http://localhost:5173 | — |
| **API** | http://localhost:3000 | — |
| **API Docs** (Swagger) | http://localhost:3000/docs | — |
| **RabbitMQ UI** | http://localhost:15672 | `fintrack` / `fintrack` |
| **Grafana** | http://localhost:3001 | `admin` / `admin` |
| **Prometheus** | http://localhost:9090 | — |
| **PostgreSQL** | localhost:5432 | `fintrack` / `fintrack` / db: `fintrack` |
| **Redis** | localhost:6379 | sem senha |

---

## Comandos do dia a dia

```bash
# Subir tudo
docker compose up -d

# Parar tudo (mantém os volumes — dados preservados)
docker compose stop

# Parar e remover volumes (reset completo do banco e cache)
docker compose down -v

# Ver logs em tempo real de um serviço específico
docker compose logs -f api
docker compose logs -f worker
docker compose logs -f postgres

# Abrir shell dentro de um container
docker compose exec api sh
docker compose exec postgres psql -U fintrack -d fintrack

# Rodar apenas os serviços de dados (banco, Redis, RabbitMQ)
# útil quando você quer rodar a API localmente com ts-node para hot reload
docker compose up -d postgres redis rabbitmq

# Rodar API localmente (fora do Docker) com hot reload
cd backend && npm run dev

# Rodar worker localmente
cd backend && npm run dev:worker

# Rodar frontend localmente
cd frontend && npm run dev
```

---

## Scripts do banco de dados

```bash
# Aplicar todas as migrations pendentes
npm run db:migrate

# Gerar nova migration a partir de mudanças no schema Drizzle
npm run db:generate

# Popular banco com dados iniciais
npm run db:seed

# Abrir Drizzle Studio (interface visual do banco)
npm run db:studio
# → abre em http://localhost:4983
```

---

## Rodando os testes

```bash
# Todos os testes
npm test --workspaces

# Apenas testes unitários (sem banco, rápido)
npm run test:unit -w backend

# Apenas testes de integração (precisa do banco rodando)
npm run test:integration -w backend

# Com watch mode (durante desenvolvimento)
npm run test:watch -w backend

# Com relatório de cobertura
npm run test:coverage -w backend
```

Para os testes de integração, o banco de testes sobe automaticamente:

```bash
# Subir ambiente de testes (banco isolado na porta 5433)
docker compose -f docker-compose.test.yml up -d

# Rodar integração apontando para o banco de testes
npm run test:integration -w backend
```

---

## Solução de problemas comuns

**Porta já em uso:**
```bash
# Ver qual processo está usando a porta 5432
lsof -i :5432
# Parar o PostgreSQL local se houver conflito
```

**Migration falhou:**
```bash
# Ver o estado atual das migrations
npm run db:status -w backend

# Resetar o banco e reaplicar do zero
docker compose down -v
docker compose up -d postgres
npm run db:migrate
npm run db:seed
```

**Worker não está consumindo jobs:**
```bash
# Verificar se o worker está conectado ao RabbitMQ
docker compose logs worker

# Verificar filas no RabbitMQ UI
# → http://localhost:15672 → Queues
# A fila fintrack.imports.csv deve existir
```

**Frontend não conecta na API:**
```bash
# Verificar se a variável VITE_API_URL está correta no .env
cat .env | grep VITE_API_URL
# Deve ser: VITE_API_URL=http://localhost:3000
```

# Variáveis de ambiente

Referência completa de todas as variáveis de ambiente do FinTrack.
Copie o `.env.example` na raiz do repositório e preencha os valores.

> Variáveis marcadas com 🔒 são sensíveis — nunca commite valores reais.

---

## Backend (`backend/.env`)

### Banco de dados

| Variável | Obrigatória | Padrão (dev) | Descrição |
|---|---|---|---|
| `DATABASE_URL` | Sim | `postgres://fintrack:fintrack@localhost:5432/fintrack` | Connection string do PostgreSQL |
| `TEST_DATABASE_URL` | Não | `postgres://fintrack:fintrack@localhost:5433/fintrack_test` | Banco isolado para testes de integração |

### Cache

| Variável | Obrigatória | Padrão (dev) | Descrição |
|---|---|---|---|
| `REDIS_URL` | Sim | `redis://localhost:6379` | Connection string do Redis |

### Mensageria

| Variável | Obrigatória | Padrão (dev) | Descrição |
|---|---|---|---|
| `RABBITMQ_URL` | Sim | `amqp://fintrack:fintrack@localhost:5672` | Connection string do RabbitMQ |

### Autenticação 🔒

| Variável | Obrigatória | Padrão (dev) | Descrição |
|---|---|---|---|
| `JWT_SECRET` | Sim | — | Secret para assinar tokens JWT. **Mínimo 32 caracteres.** |
| `JWT_ACCESS_EXPIRES_IN` | Não | `15m` | Duração do access token |
| `JWT_REFRESH_EXPIRES_IN` | Não | `7d` | Duração do refresh token |

### Servidor

| Variável | Obrigatória | Padrão (dev) | Descrição |
|---|---|---|---|
| `PORT` | Não | `3000` | Porta da API |
| `NODE_ENV` | Sim | `development` | Ambiente: `development`, `test`, `production` |
| `LOG_LEVEL` | Não | `info` | Nível de log Pino: `trace`, `debug`, `info`, `warn`, `error` |

### Upload de arquivos

| Variável | Obrigatória | Padrão (dev) | Descrição |
|---|---|---|---|
| `UPLOAD_DIR` | Não | `./uploads` | Diretório onde os extratos são salvos temporariamente |
| `MAX_FILE_SIZE_MB` | Não | `10` | Tamanho máximo de upload em megabytes |

### CORS

| Variável | Obrigatória | Padrão (dev) | Descrição |
|---|---|---|---|
| `ALLOWED_ORIGINS` | Não | `http://localhost:5173` | Origins permitidas (separadas por vírgula em produção) |

---

## Frontend (`frontend/.env`)

| Variável | Obrigatória | Padrão (dev) | Descrição |
|---|---|---|---|
| `VITE_API_URL` | Sim | `http://localhost:3000` | URL base da API backend |

---

## Produção — variáveis adicionais

Estas variáveis não são necessárias em desenvolvimento mas são obrigatórias em produção:

| Variável | Onde usar | Descrição |
|---|---|---|
| `AWS_REGION` | CI/CD + Terraform | Região AWS onde a infra é provisionada |
| `AWS_ACCESS_KEY_ID` 🔒 | CI/CD | Credencial AWS para Terraform |
| `AWS_SECRET_ACCESS_KEY` 🔒 | CI/CD | Credencial AWS para Terraform |
| `DB_PASSWORD` 🔒 | Terraform + SSM | Senha do RDS em produção |

Variáveis sensíveis de produção são armazenadas no **AWS SSM Parameter Store**
e injetadas nos containers ECS em runtime — nunca em texto puro no `docker-compose.yml` ou nos manifestos de deploy.

---

## Exemplo de `.env` para desenvolvimento

```bash
# Banco de dados
DATABASE_URL=postgres://fintrack:fintrack@localhost:5432/fintrack
TEST_DATABASE_URL=postgres://fintrack:fintrack@localhost:5433/fintrack_test

# Cache
REDIS_URL=redis://localhost:6379

# Mensageria
RABBITMQ_URL=amqp://fintrack:fintrack@localhost:5672

# Autenticação
JWT_SECRET=dev-secret-minimo-32-caracteres-aqui!!
JWT_ACCESS_EXPIRES_IN=15m
JWT_REFRESH_EXPIRES_IN=7d

# Servidor
PORT=3000
NODE_ENV=development
LOG_LEVEL=info

# Uploads
UPLOAD_DIR=./uploads
MAX_FILE_SIZE_MB=10

# CORS
ALLOWED_ORIGINS=http://localhost:5173
```

```bash
# frontend/.env
VITE_API_URL=http://localhost:3000
```

---

## Validação automática

Todas as variáveis são validadas via Zod na inicialização da API e do worker.
Se uma variável obrigatória estiver ausente ou inválida, o processo termina imediatamente com uma mensagem clara:

```
ZodError: [
  {
    "code": "invalid_type",
    "expected": "string",
    "received": "undefined",
    "path": ["JWT_SECRET"],
    "message": "Required"
  }
]
```

O sistema nunca sobe com configuração silenciosamente incorreta.
Ver `SPEC-11` (Técnicas de backend) para detalhes da implementação.

# Endpoints da API

Base URL: `http://localhost:3000` (desenvolvimento) · `https://api.fintrack.app` (produção)

Toda requisição autenticada requer o header:
```
Authorization: Bearer <access_token>
```

Respostas sempre seguem o envelope:
- Sucesso: `{ "data": ... }`
- Lista: `{ "data": [...], "pagination": { "next_cursor": ..., "has_more": ..., "count": ... } }`
- Erro: `{ "error": { "code": "...", "message": "..." } }`

---

## Auth

### `POST /auth/register`
Cria um novo usuário.

**Body:**
```json
{ "name": "Samuel Lima", "email": "samuel@email.com", "password": "Senha123!" }
```

**Resposta 201:**
```json
{ "data": { "id": "uuid", "name": "Samuel Lima", "email": "samuel@email.com" } }
```

---

### `POST /auth/login`
Autentica e retorna tokens.

**Body:**
```json
{ "email": "samuel@email.com", "password": "Senha123!" }
```

**Resposta 200:**
```json
{
  "data": {
    "accessToken": "eyJ...",
    "expiresIn": 900
  }
}
```
O `refreshToken` é retornado em cookie `HttpOnly`.

---

### `POST /auth/refresh`
Renova o access token usando o refresh token do cookie.

**Resposta 200:** mesmo formato do login.

---

### `POST /auth/logout`
Invalida o refresh token.

**Resposta 204:** sem body.

---

## Accounts

### `GET /accounts`
Lista contas do usuário autenticado.

**Resposta 200:**
```json
{
  "data": [
    {
      "id": "uuid",
      "name": "Nubank",
      "type": "corrente",
      "balance": "4320.00",
      "currency": "BRL",
      "color": "#8A05BE",
      "isArchived": false
    }
  ]
}
```

---

### `POST /accounts`
Cria nova conta.

**Body:**
```json
{ "name": "Nubank", "type": "corrente", "color": "#8A05BE" }
```

**Resposta 201:** objeto da conta criada.

---

### `GET /accounts/:id`
Retorna uma conta com saldo calculado.

---

### `PATCH /accounts/:id`
Atualiza `name`, `type` ou `color`.

---

### `DELETE /accounts/:id`
Arquiva a conta (soft delete — dados preservados).

---

## Transactions

### `GET /transactions`
Lista transações com filtros e paginação por cursor.

**Query params:**

| Param | Tipo | Descrição |
|---|---|---|
| `accountId` | UUID | Filtra por conta |
| `categoryId` | UUID | Filtra por categoria |
| `type` | `income` \| `expense` | Filtra por tipo |
| `from` | `YYYY-MM-DD` | Data inicial (inclusiva) |
| `to` | `YYYY-MM-DD` | Data final (inclusiva) |
| `q` | string | Busca por texto na descrição |
| `cursor` | string | Cursor da página anterior |
| `limit` | number | Itens por página (padrão 50, máximo 100) |

**Resposta 200:**
```json
{
  "data": [ ... ],
  "pagination": {
    "next_cursor": "2024-05-14_018f3a2b-...",
    "has_more": true,
    "count": 50
  }
}
```

---

### `POST /transactions`
Cria transação manual.

**Body:**
```json
{
  "accountId": "uuid",
  "categoryId": "uuid",
  "description": "Supermercado Extra",
  "amount": 150.00,
  "type": "expense",
  "date": "2024-05-15",
  "notes": "Compras da semana"
}
```

**Resposta 201:** objeto da transação criada.

---

### `GET /transactions/:id`
Retorna uma transação.

---

### `PATCH /transactions/:id`
Atualiza qualquer campo da transação.

---

### `DELETE /transactions/:id`
Remove a transação.

---

## Imports

### `POST /imports`
Upload de extrato. Content-Type: `multipart/form-data`.

**Form data:**
- `file`: arquivo `.csv` ou `.ofx` (máx 10MB)
- `accountId`: UUID da conta destino

**Resposta 202:**
```json
{ "data": { "jobId": "uuid", "status": "pending" } }
```

---

### `GET /imports/:jobId`
Consulta status de um job. Usar para polling.

**Resposta 200:**
```json
{
  "data": {
    "id": "uuid",
    "status": "done",
    "fileFormat": "csv",
    "fileName": "extrato-nubank.csv",
    "totalRows": 47,
    "importedCount": 45,
    "skippedCount": 2,
    "failedCount": 0,
    "startedAt": "2024-05-15T14:30:00Z",
    "finishedAt": "2024-05-15T14:30:08Z"
  }
}
```

---

### `GET /imports`
Histórico de importações do usuário.

---

## Reports

### `GET /reports/dashboard`
Dados do dashboard para o mês informado.

**Query:** `?year=2024&month=5`

**Resposta 200:**
```json
{
  "data": {
    "balance": "12840.00",
    "totalIncome": "8200.00",
    "totalExpense": "5460.00",
    "savingsRate": 33.4,
    "categoryBreakdown": [ ... ],
    "budgetAlerts": [ ... ]
  }
}
```

---

### `GET /reports/monthly`
Gastos por categoria no período.

**Query:** `?year=2024&month=5`

---

### `GET /reports/evolution`
Evolução mês a mês dos últimos N meses.

**Query:** `?months=6`

---

## Rules

### `GET /rules`
Lista regras de categorização ordenadas por prioridade.

---

### `POST /rules`
Cria nova regra.

**Body:**
```json
{
  "categoryId": "uuid",
  "ruleType": "description_contains",
  "value": { "text": "UBER" },
  "priority": 1
}
```

---

### `PATCH /rules/:id`
Atualiza uma regra.

---

### `DELETE /rules/:id`
Remove uma regra.

---

### `PATCH /rules/reorder`
Reordena as prioridades.

**Body:**
```json
{ "order": ["uuid-regra-1", "uuid-regra-2", "uuid-regra-3"] }
```

---

## Sistema

### `GET /health`
Health check sem autenticação.

**Resposta 200:**
```json
{ "status": "ok", "uptime": 3600, "timestamp": "2024-05-15T14:30:00Z" }
```

---

### `GET /metrics`
Métricas no formato Prometheus. Usado pelo scrape do Prometheus — não exposto publicamente.

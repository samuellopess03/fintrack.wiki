# Glossário

Termos do domínio financeiro e técnico usados no FinTrack.
Ao nomear variáveis, tabelas, endpoints e componentes, use sempre os termos deste glossário para manter consistência entre código e documentação.

---

## Domínio financeiro

| Termo | Definição no FinTrack |
|---|---|
| **Conta** | Representa uma conta bancária, carteira ou cartão do usuário. Tipos: `corrente`, `poupança`, `carteira`, `cartão`. |
| **Saldo** | Valor calculado dinamicamente: `SUM(receitas) - SUM(despesas)` de todas as transações da conta. Nunca armazenado diretamente. |
| **Transação** | Um movimento financeiro. Sempre associado a uma conta. Tipo `income` (receita) ou `expense` (despesa). |
| **Receita** | Transação de entrada de dinheiro. `type = 'income'`, valor positivo. |
| **Despesa** | Transação de saída de dinheiro. `type = 'expense'`, valor positivo no banco (o sinal é semântico, não numérico). |
| **Categoria** | Classificação de uma transação. Exemplos: Alimentação, Transporte, Saúde. Pode ser padrão do sistema ou criada pelo usuário. |
| **Meta de orçamento** | Limite de gasto mensal definido pelo usuário para uma categoria. Armazenado em `budget_goals`. |
| **Alerta** | Notificação gerada quando o gasto acumulado de uma categoria ultrapassa sua meta no mês corrente. |
| **Regra** | Condição configurável para categorização automática. Tipos: `description_contains`, `amount_range`, `description_regex`. |
| **Prioridade** | Ordem de avaliação das regras de categorização. Menor número = avaliada primeiro. |
| **Extrato** | Arquivo CSV ou OFX exportado de um banco contendo múltiplas transações de um período. |
| **Import Job** | Job assíncrono criado quando o usuário faz upload de um extrato. Tem ciclo de vida próprio. |
| **Não categorizado** | Categoria padrão atribuída a transações que não casam com nenhuma regra de categorização. |

---

## Ciclo de vida do Import Job

| Status | Significado |
|---|---|
| `pending` | Job publicado na fila, aguardando o worker consumir |
| `processing` | Worker está processando o arquivo |
| `done` | Processamento concluído com sucesso |
| `failed` | Processamento falhou após esgotar os retries — mensagem vai para a DLQ |

---

## Termos técnicos do sistema

| Termo | Definição |
|---|---|
| **Keyset Pagination** | Paginação por cursor usando o par `(date, id)` como ponto de referência. Mais eficiente que `OFFSET/LIMIT` para tabelas grandes. |
| **Cursor** | String opaca que representa a posição na lista paginada. Contém `date` e `id` do último item retornado. |
| **Unit of Work** | Padrão que garante que todo o processamento de um arquivo CSV/OFX é atômico — ou tudo é salvo, ou nada é. Implementado com `db.transaction()`. |
| **Strategy** | Padrão de design usado nos parsers de arquivo. `CsvParser` e `OfxParser` implementam a mesma interface `FileParser`. |
| **Chain of Responsibility** | Padrão de design usado nas regras de categorização. Cada regra é um elo da corrente; a primeira que casar retorna a categoria. |
| **DLQ** | Dead Letter Queue. Fila do RabbitMQ que recebe mensagens que falharam após todos os retries. |
| **Cache-aside** | Padrão de cache onde a aplicação tenta o Redis primeiro; em caso de miss, consulta o banco e armazena o resultado. |
| **TTL** | Time To Live. Tempo em segundos após o qual uma chave do Redis expira automaticamente. |
| **Circuit Breaker** | Padrão que para de tentar o Redis após múltiplas falhas consecutivas, evitando cascata de erros. |
| **IDOR** | Insecure Direct Object Reference. Vulnerabilidade onde um usuário acessa recurso de outro manipulando IDs na URL. Prevenida incluindo `userId` em toda query. |
| **Eventual Consistency** | O estado do sistema converge para o resultado correto após o processamento assíncrono, mas não instantaneamente. |
| **Fail-Fast** | Estratégia de validar variáveis de ambiente na inicialização e terminar o processo imediatamente se algo estiver errado. |
| **Backoff exponencial** | Estratégia de retry onde o tempo de espera entre tentativas dobra a cada falha: 1s, 2s, 4s. |

---

## Formatos de dados

| Dado | Formato em trânsito (API) | Formato no banco | Exemplo |
|---|---|---|---|
| Identificador | `string` UUID v4 | `UUID` | `"018f3a2b-c4d5-..."` |
| Valor monetário | `string` decimal | `NUMERIC(12,2)` | `"1234.56"` |
| Data de transação | `string` ISO date | `DATE` | `"2024-05-15"` |
| Timestamp | `string` ISO 8601 UTC | `TIMESTAMPTZ` | `"2024-05-15T14:30:00Z"` |
| Tipo de transação | `"income"` ou `"expense"` | `TEXT` com CHECK | — |
| Cursor de paginação | `string` opaca | — | `"2024-05-15_018f3a2b-..."` |

---

## Abreviações usadas no código

| Abreviação | Significado |
|---|---|
| `tx` | Transação financeira (objeto `Transaction`) |
| `dto` | Data Transfer Object — dado que chega na request |
| `AC` | Critério de Aceite |
| `DLX` | Dead Letter Exchange (RabbitMQ) |
| `DLQ` | Dead Letter Queue (RabbitMQ) |
| `OFX` | Open Financial Exchange — formato de extrato bancário |
| `BRL` | Brazilian Real — código ISO da moeda |
| `LGPD` | Lei Geral de Proteção de Dados Pessoais |
| `ANPD` | Autoridade Nacional de Proteção de Dados |
| `RNF` | Requisito Não Funcional |
| `RF` | Requisito Funcional |

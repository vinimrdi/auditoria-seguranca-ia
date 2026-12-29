# Multi-tenant e RLS — Isolamento de dados

Em SaaS, rastreio, agência, marketplace e qualquer app com `company_id` / `tenant_id` / `org_id`, o isolamento é a linha de defesa mais crítica. Apps gerados por IA falham aqui com frequência.

## O que verificar

### 1. Modelo de dados

- Toda tabela de negócio sensível tem coluna de tenant (`company_id`, `tenant_id`, `org_id`).
- Tabelas de junção e logs também.
- Não existe caminho de “recurso global” sem checagem explícita de papel de plataforma.

### 2. Row Level Security (ou equivalente)

- RLS **ligado** em todas as tabelas expostas via API/PostgREST.
- Nenhuma policy `USING (true)` / `WITH CHECK (true)` para papéis que não sejam service_role interno.
- Policy padrão: `company_id = (select company_id from ... where auth.uid() = id)` ou padrão equivalente seguro.
- Policies de INSERT/UPDATE/DELETE também checam tenant (não só SELECT).

### 3. Camada de aplicação

- Toda server function / API route / RPC confere tenant do usuário autenticado **antes** de ler ou escrever.
- Nunca confiar só no filtro do client (`.eq('company_id', x)`).
- IDs recebidos do cliente são revalidados contra o tenant da sessão.

### 4. Storage e Realtime

- Buckets privados por padrão.
- Policies de storage amarradas ao tenant.
- URLs assinadas com expiração curta.
- Canais realtime não vazam eventos entre empresas (filtro de tenant no subscribe e no publish).

### 5. Funções privilegiadas

- `SECURITY DEFINER`: `search_path` fixo, `GRANT EXECUTE` mínimo, checagem interna de tenant mesmo assim.
- Edge functions e crons que rodam com service role não aceitam `company_id` arbitrário do caller sem validação forte.

### 6. Testes mentais obrigatórios

Para cada tabela sensível, pergunte:

1. Com a **anon key**, consigo SELECT/INSERT/UPDATE/DELETE de outra empresa?
2. Com um **usuário autenticado da empresa A**, consigo ler/escrever dado da empresa B trocando o UUID?
3. Existe policy ou código que depende de “o client mandou o company_id certo”?

Se qualquer resposta for “sim” ou “não sei”, trate como **Falha** ou **Hipótese** com teste de confirmação.

## Severidade orientativa

| Situação | Severidade típica |
|----------|-------------------|
| RLS off ou `USING (true)` em tabela com dado de cliente | Crítica |
| IDOR confirmado em recurso sensível | Crítica / Alta |
| Filtro só no client, RLS correto no banco | Média (defesa em profundidade quebrada) |
| Storage público com objetos de tenant | Alta |
| Realtime sem filtro de tenant | Alta |

## LGPD overlap

Vazamento entre tenants de dado pessoal (localização, telefone, CPF, histórico) é incidente de segurança **e** de privacidade. Reportar nas duas frentes quando aplicável (ver `lgpd-operacional.md`).

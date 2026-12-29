# AI Failure Modes — Padrões prioritários em apps gerados por IA

Código produzido por Claude, Lovable, Cursor, Codex, Bolt, v0 e similares concentra um conjunto recorrente de falhas. Caçar **estes padrões primeiro** maximiza achados críticos reais por token.

## 1. Auth e autorização só no cliente

**Sinais:**
- `if (!user)` ou check de role dentro de componente React/Vue sem equivalente no server action / API route / middleware.
- Proteção de rota só com redirect no client (`useEffect` + `router.push`).
- SSR que já envia dados sensíveis e depois “esconde” na UI.

**Ataque:** chamar a API/server function direto com o token ou sem token.

**Busca:** server actions, `route.ts` / `api/`, middleware, policies — verificar se a mesma regra existe no servidor.

## 2. RLS ausente ou permissiva

**Sinais:**
- Tabelas expostas via PostgREST/Supabase sem policy.
- `USING (true)` / `WITH CHECK (true)` para `anon` ou `authenticated`.
- Policy “temporária” ou comentário `// TODO: restrict by company`.
- `company_id` filtrado só no client (`.eq('company_id', myId)` no JS).

**Ataque:** com a anon key, ler/escrever linhas de outro tenant.

**Busca:** migrations, `supabase/migrations`, arquivos de policy, schema SQL. Testar mentalmente: “e se eu trocar o UUID?”.

## 3. service_role / secrets no front

**Sinais:**
- `SUPABASE_SERVICE_ROLE_KEY`, `SECRET`, `PRIVATE_KEY` em variáveis `NEXT_PUBLIC_*`, `VITE_*`, `REACT_APP_*` ou hardcoded no bundle.
- Cliente criado com service role no browser.
- Chaves de mapa, WhatsApp, Stripe secret, OpenAI no client.

**Ataque:** extrair do bundle ou do network tab e agir como admin.

**Busca:** `.env*`, `process.env`, imports de client SDK, build de produção se disponível. Nunca imprima o valor — só o caminho e o nome da variável.

## 4. Mass assignment

**Sinais:**
- `req.body` / form data gravado direto no banco incluindo `role`, `company_id`, `plan`, `is_admin`, `owner_id`.
- Update que aceita qualquer campo do objeto enviado pelo cliente.

**Ataque:** usuário envia `{ "role": "admin", "company_id": "outra" }`.

**Busca:** handlers de create/update, Zod/Yup schemas incompletos, `...body` em inserts.

## 5. IDOR (Insecure Direct Object Reference)

**Sinais:**
- Endpoint recebe `id` (veículo, pedido, relatório, motorista) e não confere ownership/tenant.
- Query `where id = $1` sem `and company_id = $userCompany`.

**Ataque:** trocar UUID na URL ou no body e acessar recurso de outro cliente.

**Busca:** todas as rotas que recebem id de recurso. Verificar checagem de tenant em **cada** uma.

## 6. Rotas de debug / seed / mock

**Sinais:**
- `/api/debug`, `/api/test`, `/seed`, `/mock-login`, storybook exposto, feature flags de bypass.
- Login com senha fixa ou “dev user”.

**Ataque:** acessar em produção e elevar privilégio ou limpar dados.

**Busca:** nomes óbvios + comentários `// remove before prod` + condicionais de `NODE_ENV` mal feitas (que ainda deixam a rota no bundle).

## 7. Fail-open

**Sinais:**
- `if (!secret) { /* skip verification */ }`
- Lista de domínios vazia → permite qualquer origin.
- Rate limit `0` ou timeout `0` → sem limite.
- `catch` que retorna 200/sucesso.
- Link de compartilhamento sem expiração por padrão.

**Regra:** o sistema tem que **falhar fechado**. Ausência de controle = falha até prova em contrário.

## 8. Erros e logs verbosos

**Sinais:**
- Stack trace, SQL, nome de tabela ou path interno na resposta HTTP.
- `console.log` com token, body completo ou dado de cliente.
- Mensagens de erro diferentes para “usuário existe” vs “não existe” (enumeração).

## 9. Webhooks e integrações

**Sinais:**
- Webhook sem verificação de assinatura (ou assinatura pulada se header ausente).
- Replay sem timestamp/nonce.
- Dispositivo de rastreio que grava posição em qualquer `vehicle_id`.

## 10. MCP / tools de agente

**Sinais:**
- Tool que executa ação privilegiada sem amarrar ao tenant do token.
- OAuth sem PKCE ou `redirect_uri` aberto.
- Tool com poder maior do que a UI concede ao mesmo usuário.

---

## Ordem de caça recomendada (ROI)

1. service_role / secrets no client  
2. RLS / policies permissivas  
3. Auth só no client  
4. IDOR + mass assignment  
5. Fail-open e webhooks  
6. Debug routes e erros verbosos  
7. MCP/tools  
8. Resto do OWASP clássico  

Para cada achado, aplicar o filtro de falso positivo (alcançável + atacante controla + sem outra camada) antes de classificar como **Falha**.

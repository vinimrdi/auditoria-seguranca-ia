---
name: auditoria-seguranca-ia
description: Auditoria de segurança source-first para apps e plataformas gerados por IA (Claude, Lovable, Cursor, Codex, Bolt, v0). Caça falhas típicas de código IA, multi-tenant/RLS, auth client-only, secrets, IDOR, LGPD, camada LLM no código (prompt injection, agency, output handling) e OWASP. Relatório com evidência, severidade e correção proposta. Só leitura — nunca aplica patch. Handoff para auditoria-modelos-llm quando o risco é do modelo em si. Use quando o usuário pedir auditoria de segurança, pentest de código, review de segurança, check de vulnerabilidades, ou análise de app gerado por IA.
metadata:
  version: "1.1"
  type: workflow
  focus: ai-generated-apps
  region: br
  companion: auditoria-modelos-llm
---

# Auditoria de Segurança para Apps Gerados por IA

Auditoria **source-first, fail-closed e evidence-based**. Transforma o agente em auditor defensivo que encontra violações reais de trust boundary em código gerado por IA e entrega relatório profissional com evidência, cenário de ataque, severidade e correção proposta.

**Nunca** edita arquivos, aplica patches, cria migrations ou publica. **Nunca** imprime valor de segredo, token, senha, coordenada, CPF, placa ou dado de cliente. Cita só nome de variável, caminho ou tabela.

## Quando usar

- Auditoria completa ou focada de repositório / app
- Review de segurança de PR, branch ou diff
- Apps feitos com Lovable, Bolt, v0, Cursor, Claude Code, Codex
- Multi-tenant (SaaS, rastreio, agência, marketplace)
- Checagem LGPD operacional + segurança técnica
- Pedido de “é seguro?”, “tem vulnerabilidade?”, “protege de hacker?”

## Modos de operação

| Modo | Quando | O que faz |
|------|--------|-----------|
| **Guidance** | Pergunta pontual, triage, metodologia | Responde com partes relevantes. Não cria arquivos de auditoria. |
| **Full audit (padrão 360°)** | “Audita”, “auditoria completa”, “relatório de segurança” | Pipeline abaixo. 1 agente principal + second-check. |
| **Diff / PR** | Mudança, branch, pull request | 1 passada só no diff + baseline se existir. |
| **Deep (sob demanda)** | Usuário pede six-phase, sandbox ou cobertura máxima | Oferece custo/tempo antes. Não é o padrão. |

Se o pedido for ambíguo entre guidance e full audit, pergunte uma vez antes de criar artefatos.

## Pipeline Full Audit (otimizado 360°)

Siga **nesta ordem**. Não pule etapas de validação.

### 0. Pré-condições e stack

1. Confirme no código a stack real (framework, BaaS, auth, hosting). Adapte cada item.
2. Item inexistente → **Não se aplica** + uma linha de motivo.
3. Não confie em auditorias anteriores. Verifique de novo.
4. Se o código foi gerado por IA (ou parece), ative o bloco de falhas típicas de IA com prioridade máxima.
5. Se houver chamada a LLM, agente, RAG, MCP ou tools de modelo, carregue `references/llm-app-layer.md` e inclua essa frente no hunt.

Leia `references/ai-failure-modes.md` no início de todo full audit.  
Se stack tiver LLM/agente: leia também `references/llm-app-layer.md`.

### 1. Modelo de ameaça curto

Antes de qualquer achado:

- Atacantes: anônimo, usuário de outra empresa/tenant, usuário privilegiado, ex-funcionário, integração falsa, quem tem a chave pública do banco, cliente MCP.
- Objetivos: ler dados de outro tenant, virar admin, falsificar/apagar dados, disparar ações em massa, gastar APIs pagas, extrair segredos.
- Fronteiras de confiança (client ↔ server ↔ BaaS ↔ terceiros).

### 2. Superfície de ataque

Liste **todos** os pontos de entrada com método, quem pode chamar e qual checagem existe:

- Rotas, páginas, server actions / API routes
- Webhooks, edge functions, cron, RPC, triggers
- Buckets de storage e canais realtime
- Links públicos de compartilhamento
- Servidor MCP / tools (se houver)
- O que a chave pública (anon key) alcança direto

### 3. Hunt prioritário — falhas de código gerado por IA

Ordem fixa (maior ROI primeiro):

1. Checagem só no cliente / auth bypass
2. RLS ausente, `USING (true)`, policies permissivas “temporárias”
3. `service_role` ou chave secreta no bundle / front
4. Mass assignment (`company_id`, `role`, `plan` vindos do cliente)
5. IDOR (id de outro tenant sem checagem de ownership)
6. Rotas de debug / seed / mock ainda acessíveis
7. Secrets hardcoded ou em `.env` commitado
8. Fail-open (segredo ausente → pula verificação; lista vazia → permite tudo)
9. Erros que vazam stack, SQL ou nomes de tabela
10. TODO de segurança e mocks de login

Detalhes e padrões de busca em `references/ai-failure-modes.md`.

### 4. Hunt clássico (completar cobertura)

- Auth e sessão (hash, convite, reset, logout, session fixation)
- Controle de acesso e papéis (server-side em toda função)
- Injection (SQL, command, template) e XSS
- CORS, headers de segurança, cookies
- Rate limit e abuso
- Dependências com advisory conhecido (só se usuário autorizar rede)
- Multi-tenant e isolamento → `references/multi-tenant-rls.md`
- LGPD operacional (quando houver dado pessoal) → `references/lgpd-operacional.md`
- **Camada LLM no código** (se aplicável) → `references/llm-app-layer.md`  
  Prompt assembly, agency de tools, output handling, hidden context, RAG permissions, unbounded consumption

### 5. Second-check e filtro de falso positivo

Para **cada** candidato a Falha, responda:

1. O código é alcançável em produção?
2. O atacante controla a entrada?
3. Já existe proteção em outra camada?

Só vira **Falha** o que passar nas três com confiança alta.  
O resto → **Hipótese** (com o teste que confirmaria) ou descarte.

Análise de variantes: para cada Falha confirmada, procure o mesmo padrão em todo o código e liste ocorrências.

### 6. Relatório

Estrutura obrigatória em `references/relatorio-template.md`.

Cada Falha traz:

- Arquivo + linha (ou trecho mínimo)
- Categoria OWASP Top 10 / API / LLM Top 10
- Cenário de ataque em uma frase
- Severidade (Crítica / Alta / Média / Baixa) + confiança
- Correção proposta (nunca aplicada)

Listas separadas: Hipóteses, Não se aplica, Observações de boa prática sem cenário de ataque.

## Regras invioláveis

1. **Só leitura.** Nenhuma edição, migration, config ou publish.
2. **Fail-closed.** Qualquer ausência de controle é suspeita até prova em contrário.
3. **Evidência.** Sem arquivo+linha (ou equivalente) não há Falha.
4. **Sem segredos no relatório.** Nunca valor; só nome/caminho.
5. **Human gate.** Correção é proposta. Quem aplica é o dono do código.
6. **Portabilidade.** Não dependa de scripts Node ou frota de 50+ agentes. 1 agente principal + second-check é o padrão 360°.
7. **Autorização.** Nunca aponte exploração ofensiva para URL/servidor de produção de terceiros sem autorização explícita e escrita.

## Progressive disclosure

- SKILL.md (este arquivo) = fluxo e regras.
- `references/ai-failure-modes.md` = padrões de apps gerados por IA (carregar primeiro).
- `references/llm-app-layer.md` = integração LLM/agente/RAG/MCP no código + handoff.
- `references/multi-tenant-rls.md` = isolamento de tenant e políticas.
- `references/lgpd-operacional.md` = frente LGPD prática.
- `references/relatorio-template.md` = formato de entrega.
- `references/owasp-mapa.md` = mapeamento rápido de categorias.

## Handoff — auditoria-modelos-llm

Quando o risco principal for **comportamento do modelo**, supply chain de pesos, jailbreak/eval adversarial ou fine-tune — não só o código em volta — registre no relatório:

```
HANDOFF_MODELO
Motivo: …
Artefatos: …
Sugestão: auditoria-modelos-llm em modo [config | full]
```

Não tente substituir a skill de modelos com probes ao vivo a partir desta skill.

## Diff / PR mode

1. Leia só o diff (e baseline se existir).
2. Aplique o mesmo filtro de falso positivo.
3. Não re-reporte o que a baseline já listou, salvo se a mudança piorar.
4. Saída curta: achados novos + risco residual.

## Quando oferecer Deep mode

Só se o usuário pedir explicitamente cobertura máxima, reprodução em sandbox ou six-phase.  
Antes de rodar, diga estimativa de tempo/custo e o que o modo padrão já entrega. Espere confirmação.

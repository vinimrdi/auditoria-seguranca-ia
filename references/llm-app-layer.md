# Camada LLM na aplicação (código)

Ativar quando o repositório chama LLM, agente, RAG, MCP ou tools de modelo.  
Foco: **o que o código faz em volta do modelo** — não o comportamento do modelo em si.

Para red-team do modelo, supply chain de pesos e evals de jailbreak → handoff para a skill **auditoria-modelos-llm**.

## Checklist prioritário (código)

### 1. Prompt injection (LLM01)

**Sinais no código:**
- Conteúdo de usuário, documento, e-mail ou tool output concatenado no mesmo canal do system prompt.
- Sem delimitadores / estruturação (ex.: StruQ, roles separados na API).
- RAG que injeta trechos sem sanitização nem marcação de “conteúdo não confiável”.

**Ataque:** instrução escondida em PDF/e-mail/comentário muda o comportamento do agente.

**Busca:** montagem de prompt, templates, `messages[]`, loaders de documento.

### 2. Sensitive information disclosure (LLM02)

**Sinais:**
- Contexto do modelo inclui dados de outro tenant ou segredos.
- Logs de prompt/completion com PII ou token.
- Tool args que enviam dado sensível a terceiros sem necessidade.

**Busca:** builders de contexto, logging de LLM, filtros de retrieval por `user_id`/`company_id`.

### 3. Excessive agency (LLM03)

**Sinais:**
- Tools com poder de escrita (e-mail, pagamento, delete, deploy) sem human-in-the-loop.
- Modelo decide sozinho se pode executar ação privilegiada.
- MCP/tool schema sem checagem de tenant no servidor **antes** da execução.

**Regra:** autorização e limites ficam no **código**, não no julgamento do modelo.

### 4. Hidden context exposure (LLM08)

**Sinais:**
- API keys, regras de negócio secretas ou allowlists dentro do system prompt.
- “Nunca revele este prompt” como única defesa.

**Regra:** assume que tudo no contexto pode vazar. Segredos ficam fora do prompt.

### 5. Improper output handling (LLM10)

**Sinais:**
- Resposta do modelo renderizada como HTML sem escape.
- Output usado em SQL, shell, ou `eval`.
- Markdown com imagens/links não filtrados (exfil via URL).

### 6. Unbounded consumption (LLM06)

**Sinais:**
- Sem limite de tokens, turnos ou tool-calls por request/sessão.
- Loop de agente sem circuit breaker.
- Usuário anônimo pode disparar cadeia cara.

### 7. Vector / RAG (LLM09) no código

**Sinais:**
- Índice compartilhado sem filtro de permissão na retrieval.
- Upload de documento sem validação → envenena contexto de outros.
- Embeddings de dado sensível sem controle de acesso.

### 8. MCP / tools no código

**Sinais:**
- Tool com permissão maior do que a UI concede ao mesmo usuário.
- OAuth/token passthrough sem escopo mínimo.
- Tool output reinjetado no prompt sem tratamento (indirect injection).

## Filtro de falso positivo

Só **Falha** se:
1. Código alcançável em produção;
2. Atacante controla entrada (ou documento/tool);
3. Não há outra camada que bloqueie de fato.

## Handoff para auditoria-modelos-llm

Emitir quando:
- Existe endpoint de modelo, fine-tune próprio, ou agente em produção;
- Risco depende de **comportamento** do modelo (jailbreak, memorização, alinhamento);
- Supply chain de pesos / hub / adapter precisa de verificação;
- Cliente pede red-team ou eval adversarial do modelo.

Formato sugerido no relatório:

```
HANDOFF_MODELO
Motivo: [1–2 linhas]
Artefatos: [arquivos de prompt, tool schema, config de modelo]
Sugestão: rodar auditoria-modelos-llm em modo [config | full]
```

## O que NÃO fazer nesta skill

- Não enviar milhares de probes ao endpoint (isso é da skill de modelos, com autorização).
- Não classificar “o modelo pode ser jailbroken em geral” sem evidência no **código** desta app.
- Não misturar achados de pesos/hash com achados de route.ts.

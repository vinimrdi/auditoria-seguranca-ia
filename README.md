# auditoria-seguranca-ia

Skill de auditoria de segurança **source-first** otimizada para apps e plataformas gerados por IA (Claude, Lovable, Cursor, Codex, Bolt, v0 e similares).

Foco em:

- Falhas típicas de código gerado por IA (RLS, service_role no front, auth só no client, IDOR, mass assignment, fail-open)
- Multi-tenant / isolamento de dados
- Camada LLM no código (prompt injection, excessive agency, output handling, hidden context)
- LGPD operacional (quando há dado pessoal)
- Relatório profissional com evidência, severidade e correção proposta
- **Só leitura** — nunca aplica patch
- Handoff para **auditoria-modelos-llm** quando o risco é do modelo em si

## Instalação

Copie a pasta `auditoria-seguranca-ia` para o diretório de skills do seu agente:

```bash
# Exemplos
cp -r auditoria-seguranca-ia ~/.claude/skills/
# ou
cp -r auditoria-seguranca-ia .agents/skills/
# ou o caminho que o seu harness usa
```

## Uso

Peça explicitamente, por exemplo:

- “Roda a auditoria de segurança completa neste repo”
- “Audita este app gerado no Lovable com a skill auditoria-seguranca-ia”
- “Review de segurança só do diff desta PR”
- “Checa multi-tenant e RLS”

## Estrutura

```
auditoria-seguranca-ia/
├── SKILL.md                          # Fluxo principal e regras (v1.1)
├── README.md
├── references/
│   ├── ai-failure-modes.md           # Padrões prioritários de apps IA
│   ├── llm-app-layer.md              # LLM/agente/RAG/MCP no código + handoff
│   ├── multi-tenant-rls.md           # Isolamento de tenant
│   ├── lgpd-operacional.md           # Frente LGPD prática
│   ├── relatorio-template.md         # Formato de entrega
│   └── owasp-mapa.md                 # Classificação rápida
└── assets/                           # (reservado)
```

Skill irmã: **auditoria-modelos-llm** (comportamento do modelo, supply chain de pesos, red-team autorizado).

## Design 360°

- 1 agente principal + second-check (não frota de 100 agentes)
- AI-failure-modes primeiro (maior ROI)
- Filtro de falso positivo obrigatório
- Portável (sem dependência de scripts Node obrigatórios)
- Modo Diff para o dia a dia
- Deep/six-phase só sob demanda

## Licença de uso

Uso autorizado e defensivo. Não usar para atacar sistemas de terceiros sem autorização explícita.

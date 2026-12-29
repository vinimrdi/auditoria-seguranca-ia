# Template de relatório de auditoria

Use este formato em todo full audit. Linguagem clara, profissional, em português (ou no idioma do usuário). Sem jargão vazio.

---

# Relatório de Auditoria de Segurança

**Alvo:** [repo / app / caminho]  
**Data:** [YYYY-MM-DD]  
**Modo:** Full audit 360° (source-first, só leitura)  
**Stack identificada:** [framework, BaaS, auth, hosting]  
**Escopo:** [o que foi coberto / o que ficou de fora]

## Resumo executivo

- X Falhas (Críticas: a, Altas: b, Médias: c, Baixas: d)
- Y Hipóteses que precisam de teste
- Principais riscos em 3–5 linhas (impacto de negócio, não só técnico)
- Recomendação prioritária (o que corrigir primeiro)

## Modelo de ameaça (resumo)

Atacantes considerados e o que cada um busca. Fronteiras de confiança.

## Superfície de ataque (resumo)

Lista condensada dos pontos de entrada relevantes.

## Falhas confirmadas

Para cada uma:

### [F-01] Título curto

| Campo | Valor |
|-------|--------|
| Severidade | Crítica / Alta / Média / Baixa |
| Confiança | Alta |
| OWASP | A0x:… / API / LLM |
| Onde | `caminho/arquivo.ts:123` |
| Cenário de ataque | Uma frase: quem faz o quê e o que obtém |
| Evidência | Trecho mínimo ou descrição precisa do fluxo |
| Correção proposta | Passos concretos (código ou config). **Não aplicada.** |
| Variantes | Outras ocorrências do mesmo padrão |

Ordene por severidade (Crítica → Baixa).

## Hipóteses

Itens que não passaram no filtro de falso positivo ou precisam de teste dinâmico / acesso a painel.

| ID | Descrição | Teste que confirmaria |
|----|-----------|------------------------|

## Não se aplica

Itens do checklist irrelevantes para esta stack, com motivo de uma linha.

## Observações (sem cenário de ataque claro)

Boas práticas ausentes, dívida técnica de segurança, melhorias. Uma linha cada. Não misturar com Falhas.

## Mapa OWASP (opcional)

Tabela rápida: categoria → quantos achados.

## Próximos passos sugeridos

1. Corrigir Críticas e Altas na ordem indicada  
2. Re-rodar auditoria (ou modo Diff) após os patches  
3. [Testes manuais / painel do provedor que o código não mostra]  
4. [LGPD / contrato se aplicável]

## Limitações desta auditoria

- Source-first: não executou o app nem atacou endpoints ao vivo (salvo se o usuário autorizou explicitamente e o ambiente era isolado).  
- Configuração só no painel do provedor (MFA, allowlist de chave de mapa, etc.) aparece como verificação manual.  
- Achados são leads fortes com evidência de código; dono do sistema confirma antes de tratar como prova em produção.

---

**Regra:** nunca incluir valor de segredo, token, senha, dado pessoal real ou coordenada no relatório.

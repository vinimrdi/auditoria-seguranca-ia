# Mapa rápido OWASP (referência)

Use para classificar cada Falha. Não precisa citar o texto integral.

## OWASP Top 10 (Web) — âncoras comuns

| Código | Nome curto | Onde costuma aparecer em apps IA |
|--------|------------|----------------------------------|
| A01 | Broken Access Control | IDOR, falta de check de tenant, auth só no client |
| A02 | Cryptographic Failures | Secrets no front, HTTP sem HSTS, dados sensíveis em claro |
| A03 | Injection | SQL concatenado, command injection, template injection |
| A04 | Insecure Design | Fail-open, ausência de rate limit, links públicos eternos |
| A05 | Security Misconfiguration | Debug routes, headers ausentes, CORS `*`, RLS off |
| A06 | Vulnerable Components | Dependências com CVE alcançável |
| A07 | Identification & Auth Failures | Session, reset de senha, enumeração, MFA ausente em admin |
| A08 | Software & Data Integrity | Webhook sem assinatura, deserialização insegura |
| A09 | Security Logging Failures | Sem audit log de ações admin, logs com PII |
| A10 | SSRF | Fetch de URL controlada pelo usuário sem allowlist |

## OWASP API Security (seleção)

- API1 Broken Object Level Authorization → IDOR  
- API2 Broken Authentication  
- API3 Broken Object Property Level Authorization → mass assignment  
- API5 Broken Function Level Authorization  
- API8 Security Misconfiguration  

## OWASP LLM / Agent (quando houver IA no produto)

- Prompt injection / tool abuse  
- Excessive agency (tool com poder demais)  
- Sensitive information disclosure no contexto do modelo  
- Insecure plugin/MCP design  

## Severidade (orientação)

| Severidade | Critério prático |
|------------|------------------|
| **Crítica** | Acesso não autorizado a dado sensível de outro tenant ou RCE / takeover sem interação |
| **Alta** | Bypass de auth/authz em função importante, vazamento de segredo utilizável, IDOR em recurso valioso |
| **Média** | Defesa em profundidade quebrada, exposição limitada, misconfig explorável com pré-condição |
| **Baixa** | Boa prática ausente com cenário de ataque fraco ou impacto baixo |

Sempre amarre severidade a **cenário de ataque concreto**, não a checklist genérico.

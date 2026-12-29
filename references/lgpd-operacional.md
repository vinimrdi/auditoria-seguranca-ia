# LGPD operacional (frente de privacidade)

Ativar esta frente quando o sistema trata **dado pessoal** (identificável ou identificável em combinação): nome, e-mail, telefone, CPF, CNH, localização de pessoa, placa associada a motorista, etc.

Não substitui assessoria jurídica. Foca no que o **código e a operação** mostram.

## 1. Inventário mínimo

- Quais tabelas/campos guardam dado pessoal?
- Há dado sensível na prática (localização contínua, saúde, biometria, criança)?
- Dado de menor? (se sim, rigor máximo)

## 2. Base legal e finalidade (código + textos)

- O sistema coleta só o necessário para a finalidade declarada?
- Há consentimento registrado quando a base for consentimento?
- Opt-out / revogação implementados de forma verificável?

## 3. Direitos do titular

Verificar se existem caminhos (mesmo que manuais documentados) para:

- Acesso / exportação
- Correção
- Eliminação (com cascata e backups)
- Portabilidade quando aplicável

Se só existe “fale com o suporte” sem procedimento, registrar como gap operacional.

## 4. Controlador vs operador

- O app é o controlador ou processa dado para o cliente (operador)?
- Contratos/DPA e subprocessadores: o código revela integrações (WhatsApp, mapa, e-mail, analytics) que deveriam estar listadas.

## 5. Segurança como obrigação LGPD

- Criptografia em trânsito (HTTPS/HSTS) e em repouso (provedor).
- Controle de acesso e isolamento de tenant (ver `multi-tenant-rls.md`).
- Logs sem dado pessoal em excesso; retenção definida.
- Notificação de incidente: existe runbook? (se não estiver no repo, marcar “Não verificável pelo código”).

## 6. Retenção e exclusão

- Soft-delete vs hard-delete.
- Cascata em dados relacionados (posições, alertas, arquivos).
- Backups e réplicas: dado “apagado” ainda existe?

## 7. Transferência internacional

- Providers (Supabase, Vercel, AWS, Meta, Google) e região.
- Se dado sai do Brasil, há menção a cláusulas/mecanismos? (frequentemente só verificável em contrato, não no código).

## Como reportar

- Separar achados de **segurança técnica** dos de **privacidade/operacional**.
- Quando um vazamento técnico expõe dado pessoal, marcar ambos.
- Nunca incluir no relatório exemplos com dado real de pessoa.

## Severidade orientativa (privacidade)

| Situação | Severidade |
|----------|------------|
| Localização/pessoa identificável acessível cross-tenant | Crítica |
| Exportação/exclusão inexistente para titular | Alta (operacional) |
| Consentimento não registrado onde é a base | Alta |
| Logs com PII excessiva e sem retenção | Média |

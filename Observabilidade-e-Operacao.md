# Observabilidade e Operação

Detalhes técnicos e procedimentos estão em [`docs/observability.md`](https://github.com/ifpebj-ti/gestao-uep-vegetais/blob/main/docs/observability.md), [`docs/u2-operations.md`](https://github.com/ifpebj-ti/gestao-uep-vegetais/blob/main/docs/u2-operations.md), [`docs/deploy-oracle.md`](https://github.com/ifpebj-ti/gestao-uep-vegetais/blob/main/docs/deploy-oracle.md) e [`docs/stack-management.md`](https://github.com/ifpebj-ti/gestao-uep-vegetais/blob/main/docs/stack-management.md).

## Observabilidade

Existe overlay Docker Compose opcional (`ENABLE_OBSERVABILITY=true`) com Prometheus, Grafana, Tempo, Alertmanager, Blackbox Exporter e PostgreSQL Exporter, além de exportação de métricas/traces configurável. O overlay é desativado por padrão. Sua existência no repositório não comprova ativação em produção.

Credenciais e rotas administrativas devem permanecer protegidas; siga o procedimento de acesso por túnel SSH do runbook. Não exporte senha, token, cookie, corpo ou dados pessoais desnecessários em logs, métricas ou traces.

## Gerenciamento da stack

Dockge é outro overlay opcional (`ENABLE_STACK_MANAGER=true`), também desabilitado por padrão. A interface deve ficar limitada a localhost e ser acessada via túnel SSH. O socket Docker implica privilégio administrativo no host; restrinja o acesso a administradores da VM. Consulte o guia de hardening antes de habilitar.

## Operação segura

- Use o deploy documentado e mantenha `.env` e chaves fora do Git.
- Faça backup e verifique migrations/health antes de mudanças operacionais.
- Preserve volumes nomeados; não use `down -v` no ambiente persistente.
- Evidências de CI/homologação não equivalem a validação de rollback ou overlays na VM real.

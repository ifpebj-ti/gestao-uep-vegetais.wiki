# Guia de Execução, Configuração e Operação

> Revisado em 15/12/2026. Procedimentos completos em [`docs/u2-operations.md`](https://github.com/ifpebj-ti/gestao-uep-vegetais/blob/main/docs/u2-operations.md), [`docs/deploy-oracle.md`](https://github.com/ifpebj-ti/gestao-uep-vegetais/blob/main/docs/deploy-oracle.md) e [`docs/homologation-runbook.md`](https://github.com/ifpebj-ti/gestao-uep-vegetais/blob/main/docs/homologation-runbook.md).

## Pré-requisitos e execução local

Instale Docker Engine/Desktop e Docker Compose v2. Na raiz do repositório:

```bash
cp .env.example .env
# Configure os segredos locais exigidos; nunca versione .env.
docker compose config --quiet
docker compose up -d --build --wait
docker compose ps
```

No PowerShell, use `Copy-Item .env.example .env`. Consulte o `.env.example` e o README para portas e variáveis atuais, sem copiar credenciais reais para a Wiki.

## Persistência e ambientes descartáveis

PostgreSQL usa volume nomeado no Compose padrão. `docker compose down` para os serviços sem remover o volume. `down -v` apaga o volume e deve ser usado somente com ambientes descartáveis de teste/integração/homologação, após confirmar o projeto Compose correto.

## Deploy e saúde

O deploy oficial é automatizado pelo workflow `Deploy to Oracle VM` após integração na `main`. A VM mantém `.env` fora do Git; secrets do GitHub fornecem o acesso SSH. Verificações, backups, migrations e rollback estão no runbook canônico. Uma execução CI bem-sucedida não prova um rollback executado na VM.

## Overlays opcionais

- Observabilidade: `ENABLE_OBSERVABILITY=true`.
- Dockge: `ENABLE_STACK_MANAGER=true`, desabilitado por padrão, porta local via túnel SSH. Acesso ao socket Docker equivale a privilégio administrativo.

A configuração presente no repositório não significa que qualquer overlay esteja habilitado no ambiente de produção. Veja [Observabilidade e Operação](Observabilidade-e-Operacao).

## Não fazer

- Não publicar PostgreSQL, Mailpit, Grafana ou Dockge diretamente na internet.
- Não executar carga contra produção; use o ambiente k6 descartável.
- Não usar `down -v` no ambiente persistente.
- Não registrar senhas, tokens, cookies ou dados pessoais em logs/issues.

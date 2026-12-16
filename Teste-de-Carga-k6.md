# Teste de Carga com k6

O script e os procedimentos canônicos estão em [`docs/load-testing.md`](https://github.com/ifpebj-ti/gestao-uep-vegetais/blob/main/docs/load-testing.md). A execução usa Compose/homologação descartável; nunca aponte a carga para produção ou ambiente compartilhado.

## Evidência CI

A execução [k6 Load Test #49207451842](https://github.com/ifpebj-ti/gestao-uep-vegetais/actions/runs/49207451842) terminou com sucesso em 14/12/2026. Ensaio de 1 minuto: 127.042 requisições, 2.097,24 req/s, p95 global 18,07 ms, p99 30,78 ms, 0% de erros e 100% de checks; 24 thresholds passaram. A autenticação teve apenas 24 requisições/8 logins por limite de taxa.

Os artefatos de resumo estão anexados à execução do workflow. O resultado é uma medição pontual em runner e banco descartável, com massa reduzida; não determina capacidade máxima nem garante desempenho de produção.

## Próximas medições

Comparar ensaio mais longo e telemetria de CPU/memória/pool de conexões, mantendo limites seguros, massa sintética identificada e teardown completo. Registre parâmetros, commit, percentis, erros e limitações; não ajuste thresholds sem evidência e revisão.

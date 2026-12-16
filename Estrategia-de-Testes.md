# Estratégia de Testes

Esta página resume a estratégia versionada em [`docs/testing-strategy.md`](https://github.com/ifpebj-ti/gestao-uep-vegetais/blob/main/docs/testing-strategy.md). Os detalhes e comandos são mantidos no repositório.

## Camadas

| Camada | Ferramentas | Cobertura |
|---|---|---|
| Backend | JUnit 5, Mockito, Spring MockMvc, JaCoCo | Unitários e web/security; perfil `integration` executa `*IT.java` contra PostgreSQL descartável |
| Frontend | Vitest, React Testing Library, user-event, V8 | Unidade/componentes em jsdom |
| Integração | Maven Failsafe, Docker Compose e PostgreSQL | Persistência, migrations e fronteiras de autorização |
| Segurança/artefatos | CodeQL, Semgrep, OWASP ZAP e Trivy | Análise estática, dinâmica e imagem; os workflows têm escopos distintos |

Não há atualmente uma suíte automatizada de navegação E2E em browser. Smoke tests de homologação e integração não devem ser descritos como E2E de navegador.

## Antes de abrir/atualizar PR

1. Executar `cd backend; mvn verify` (ou o perfil de integração documentado).
2. Executar `cd frontend; npm ci; npm run lint; npm run test:coverage; npm run build`.
3. Verificar `git diff --check`, atualizar documentação afetada e revisar secrets/dados pessoais.
4. Conferir os checks obrigatórios da PR; corrigir falhas, não desabilitá-las para passar.

## Cobertura

Os gates configurados são **80% de linhas no backend** e **78% no frontend**. Na execução CI [49433823758](https://github.com/ifpebj-ti/gestao-uep-vegetais/actions/runs/49433823758), em 15/12/2026, foram medidos 93,56% e 90,13%, respectivamente. São resultados daquela execução; os gates continuam nos limiares configurados e a meta deve ser sustentada por novas execuções. O resumo e relatórios estão nos artefatos da CI.

## Limites da evidência

CI Docker não equivale a validação na VM Oracle. A cobertura de linhas não substitui testes de branches nem revisão de risco. O teste k6 é descrito em [Teste de Carga com k6](Teste-de-Carga-k6) e não deve ser executado contra produção.

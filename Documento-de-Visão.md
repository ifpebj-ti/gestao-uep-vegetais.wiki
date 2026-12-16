# Documento de Visão do Projeto

> **Estado:** visão consolidada, alinhada à versão atual do produto. Revisada em 15/12/2026.

## Contexto

As Unidades de Ensino e Produção Vegetais precisam registrar planejamento, manejo e produção de forma rastreável. O Terrarium moderniza esse trabalho para o IFPE - Campus Belo Jardim, substituindo registros dispersos por fluxos digitais para alunos, professores, técnicos e administração.

## Objetivo

Oferecer uma aplicação Web/PWA para gestão espacial e produtiva das UEPs Vegetais, apoiando planejamento de ciclos, acompanhamento de atividades, fichas de campo e histórico. As permissões são determinadas pelo backend conforme papel e vínculo institucional/UEP.

## Escopo atual

- autenticação institucional, login Google validado no backend, gestão de papéis e sessões;
- canteiros, fichas persistidas, equipes responsáveis, histórico e previsões agronômicas;
- cronogramas e módulos de Olericultura e Fruticultura conforme as permissões disponíveis;
- PostgreSQL, migrations Flyway, execução Docker Compose e CI/CD com testes e varreduras de segurança;
- documentação operacional e releases rastreáveis.

Fora do escopo atual estão faturamento, vendas, automação física por IoT e integração direta com ERPs. Recursos futuros precisam ser acompanhados por Issue e critérios de aceite. Não assumir sincronização offline-first sem confirmação explícita no código e na documentação atual.

## Stakeholders e necessidades

| Stakeholder | Necessidade |
|---|---|
| Estudantes | Consultar a UEP e registrar/acompanharem atividades autorizadas |
| Professores | Planejar, revisar fichas e acompanhar turmas, canteiros e atividades |
| Técnicos | Consultar estado operacional e apoiar execução no campo |
| Administração/coordenação | Administrar perfis, vínculos e acesso às UEPs |
| Operação e desenvolvimento | Executar, testar, publicar e manter a solução com segurança |

## Riscos e respostas

| Risco | Resposta |
|---|---|
| Erro de autorização | Controle no servidor e testes de fronteira |
| Dependência do Google OAuth | Configuração documentada e validação backend; provedor é dependência externa |
| Perda/inconsistência de dados | Persistência transacional, migrations, backups e testes de integração |
| Falhas de segurança/dependências | CodeQL, Semgrep, ZAP, Trivy e processo de correção via Issue |
| Documentação desatualizada | Manter `docs/` como fonte canônica e revisar Wiki em mudanças relevantes |

## Critérios de sucesso

1. Perfis e permissões relevantes documentados e verificáveis no servidor.
2. Registros centrais de UEP, canteiro, ficha e histórico rastreáveis.
3. Alterações validadas por testes, lint/build e gates de segurança aplicáveis.
4. Ambiente reproduzível conforme documentação e arquivos Docker versionados.
5. Releases, CHANGELOG e versões coerentes.

## Documento canônico

Esta página resume [`docs/product-vision.md`](https://github.com/ifpebj-ti/gestao-uep-vegetais/blob/main/docs/product-vision.md). Em caso de divergência, prevalece o documento versionado no repositório.

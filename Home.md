# 🌿 Wiki do Projeto Terrarium

## Visão geral

O Terrarium é uma aplicação Web/PWA para apoiar o planejamento, o manejo e a rastreabilidade das Unidades de Ensino e Produção Vegetais do IFPE - Campus Belo Jardim. O sistema possui jornadas para alunos, professores e administração, com autorização aplicada no backend.

## Estado do projeto

| Área | Estado documentado |
| :--- | :--- |
| Autenticação, perfis e autorização | Implementados; os domínios e vínculos institucionais são validados pelo backend |
| Olericultura | Canteiros, fichas persistidas, equipe responsável, histórico e previsão agronômica disponíveis conforme perfil/UEP |
| Fruticultura | Módulos e APIs próprios disponíveis conforme perfil/UEP |
| Persistência | PostgreSQL via Compose; migrations Flyway |
| Testes | Suítes backend/frontend, integração com PostgreSQL e gates CI; veja [Estratégia de Testes](Estrategia-de-Testes) |
| Segurança | CodeQL, Semgrep, ZAP e Trivy em workflows; veja [Segurança, Privacidade e LGPD](Seguranca-Privacidade-e-LGPD) |
| Operação | Deploy em VM Oracle documentado; Dockge e observabilidade são overlays opcionais e não se presume que estejam habilitados em produção |
| Carga | Ensaio k6 realizado em CI em ambiente descartável; não é certificação de capacidade de produção |
| Offline-first | Não faz parte do escopo deste diagrama/guia de arquitetura; confira a implementação e a visão atual antes de assumir sincronização offline |

## Documentação

### Produto e requisitos

- [Documento de Visão](Documento-de-Visão)
- [User Stories](User-Stories)
- [Análise de Concorrência](Análise-de-Concorrência)
- [Manual de Uso](Manual-de-Uso)

### Arquitetura, segurança e qualidade

- [Arquitetura e Modelagem](Arquitetura-e-Modelagem)
- [Modelagem de Ameaças](Modelagem-de-Ameacas)
- [Guia de Boas Práticas de Desenvolvimento Seguro](Guia-de-Boas-Práticas-de-Desenvolvimento-Seguro)
- [Estratégia de Testes](Estrategia-de-Testes)
- [Segurança, Privacidade e LGPD](Seguranca-Privacidade-e-LGPD)

### Operação

- [Guia de Execução, Configuração e Operação](Guia-de-Execução-Configuração-e-Operação)
- [Observabilidade e Operação](Observabilidade-e-Operacao)
- [Teste de Carga com k6](Teste-de-Carga-k6)
- [Status da documentação U2](https://github.com/ifpebj-ti/gestao-uep-vegetais/blob/main/docs/u2-documentation-status.md)

## Fonte de verdade e atualização

Os detalhes técnicos mantidos junto ao código em [`docs/`](https://github.com/ifpebj-ti/gestao-uep-vegetais/tree/main/docs) são a fonte canônica. Esta Wiki resume e facilita a navegação; em caso de divergência, prevalece a documentação versionada no repositório. Status de release, execução de CI e produção podem mudar e devem ser confirmados nos links das respectivas fontes.

## Equipe

| Nome | Função | Responsabilidades |
| :--- | :--- | :--- |
| Isabela de França | Frontend e UI/UX | Interface, prototipagem e experiência do usuário |
| Ítalo Ruan | Backend e banco de dados | API, autenticação, regras de negócio e modelagem |
| Antonio Macêdo | DevSecOps, infraestrutura e QA | Governança, containers, automação e qualidade |

## Como interpretar

- **Implementado:** existe no código; confira os testes e a documentação vinculada para o nível de validação.
- **Opcional:** depende de configuração explícita no ambiente, como overlays de operação.
- **Planejado/pendente:** exige Issue e não deve ser apresentado como disponível.
- **Medição pontual:** resultado de uma execução específica; não garante desempenho ou cobertura em execuções futuras.

# 🌿 Wiki do Projeto Horta Fácil

## Visão geral

O Horta Fácil é um projeto de modernização de um software acadêmico legado de planejamento agrícola. A solução pretende apoiar pequenos produtores, horticultores, técnicos e estudantes no planejamento de hortas e no escalonamento contínuo da produção.

O repositório encontra-se em desenvolvimento inicial. A base atual contém a infraestrutura Docker, uma API Spring Boot com autenticação JWT e a estrutura inicial do frontend. O motor agronômico, o calendário, o Kanban e o suporte offline-first ainda são funcionalidades planejadas.

## Status resumido

| Área | Situação |
| :--- | :--- |
| Visão e requisitos | Documentados |
| Arquitetura e modelo de domínio | Definidos em evolução |
| Backend e autenticação | Implementação inicial |
| Banco PostgreSQL | Configurado no ambiente Docker |
| Frontend | Estrutura inicial |
| Motor de escalonamento | Planejado |
| Calendário e Kanban | Planejados |
| PWA/offline-first | Planejado |

## Funcionalidades do produto

As funcionalidades abaixo fazem parte da visão do produto e devem ser tratadas como planejadas até que possuam implementação e validação:

- dimensionamento de canteiros e área;
- cadastro de culturas e parâmetros agronômicos;
- calendário de cultivo;
- painel operacional de tarefas;
- estimativa de consumo hídrico;
- ajuste por perdas;
- operação offline-first e sincronização.

## Documentação

### Produto e requisitos

- [Documento de Visão do Projeto](Documento-de-Visão)
- [User Stories](User-Stories)
- [Análise de Concorrência](Análise-de-Concorrência)

### Arquitetura e segurança

- [Arquitetura e Modelagem](Arquitetura-e-Modelagem)
- [Modelagem de Ameaças](Modelagem-de-Ameacas)
- [Guia de Boas Práticas de Desenvolvimento Seguro](Guia-de-Boas-Práticas-de-Desenvolvimento-Seguro)

### Execução e operação

- [Guia de Execução, Configuração e Operação](Guia-de-Execução-Configuração-e-Operação)

## Equipe

| Nome | Função | Responsabilidades |
| :--- | :--- | :--- |
| Isabela de França | Frontend e UI/UX | Interface, prototipagem e experiência do usuário |
| Ítalo Ruan | Backend e banco de dados | API, autenticação, regras de negócio e modelagem |
| Antonio Macêdo | DevSecOps, infraestrutura e QA | Governança, containers, automação e qualidade |

## Como interpretar esta Wiki

- **Implementado:** existe no código e foi validado;
- **Implementação inicial:** existe parcialmente ou ainda não cobre o fluxo completo;
- **Documentado:** requisito ou decisão registrada, sem indicar implementação;
- **Planejado:** faz parte da visão futura do produto.

Esta página deve ser atualizada quando o status de uma funcionalidade mudar.

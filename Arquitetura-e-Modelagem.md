# Arquitetura Geral e Modelagem de Dados

> **Status:** em evolução  
> **Escopo:** arquitetura proposta e modelo de domínio do Horta Fácil  
> **Última revisão:** 29/09/2026

Este documento descreve a arquitetura pretendida para a modernização do Horta Fácil e diferencia o que já existe no repositório do que ainda está planejado.

## 1. Estado atual da solução

| Área | Implementação atual | Situação |
| :--- | :--- | :--- |
| Backend | Java 21, Spring Boot, Spring Web, Spring Security, Spring Data JPA e Bean Validation | Implementado inicialmente |
| Autenticação | JWT assinado com HMAC256 e senhas protegidas com BCrypt | Implementado inicialmente |
| Banco de dados | PostgreSQL 16 executado via Docker Compose | Infraestrutura configurada |
| Frontend | Estrutura inicial servida por Nginx | Em desenvolvimento |
| PWA/offline-first | Não implementado no estado atual | Planejado |
| Motor agronômico | Ainda não disponível no código atual | Planejado |
| Kanban e calendário | Ainda não disponíveis no código atual | Planejado |

As referências oficiais para a implementação atual são o `backend/pom.xml`, o `docker-compose.yml`, o `backend/src` e o `frontend/package.json`.

## 2. Arquitetura alvo

A arquitetura alvo utiliza três camadas, mantendo as regras de negócio independentes da interface e da persistência:

```text
Frontend web/PWA
        │ HTTP/JSON
        ▼
API REST Spring Boot
        │ JPA/Hibernate
        ▼
PostgreSQL
```

### 2.1. Camada de apresentação

A interface será uma aplicação web responsiva, com possibilidade de evolução para PWA. Ela deverá consumir a API REST e oferecer:

- cadastro e consulta de hortas;
- cadastro de modelos de cultivo;
- dimensionamento agrícola;
- calendário de cultivo;
- painel operacional de tarefas;
- suporte offline, quando a sincronização for definida e implementada.

React, Tailwind, Lucide e outras bibliotecas de frontend só devem ser consideradas tecnologias oficiais depois de serem adicionadas ao `frontend/package.json` e utilizadas pelo frontend.

### 2.2. Camada de aplicação

O backend atual é uma API REST em Spring Boot. A organização deverá separar:

- controladores HTTP e DTOs;
- serviços com regras de negócio;
- entidades e repositórios de persistência;
- autenticação e autorização;
- validações e tratamento de erros;
- testes unitários e de integração.

O motor de escalonamento agrícola deverá ser implementado como um serviço de domínio testável, sem depender diretamente de controladores ou de consultas ao banco.

### 2.3. Camada de persistência

O PostgreSQL 16 é executado pelo Docker Compose e acessado pelo backend por meio do Spring Data JPA/Hibernate. O ambiente utiliza volume nomeado para persistência local.

Antes de considerar a solução pronta para produção, ainda será necessário definir:

- estratégia de migração de banco;
- política de backup e restauração;
- constraints e índices;
- retenção e auditoria de dados;
- separação das configurações por ambiente.

## 3. Modelo de domínio proposto

O modelo abaixo representa o domínio planejado. Ele não deve ser interpretado como tabelas já existentes enquanto as entidades e migrações não forem implementadas.

### 3.1. Entidades principais

| Entidade | Responsabilidade |
| :--- | :--- |
| `usuarios` | Identidade, credenciais e perfil de acesso |
| `hortas` | Unidades produtivas e dimensões dos canteiros |
| `modelos_cultivo` | Parâmetros agronômicos de uma espécie/cultivar |
| `planejamentos` | Metas, datas e resultados do dimensionamento |
| `tarefas` | Atividades de semeadura, transplantio, colheita e limpeza |
| `perdas` | Registro de perdas e motivo do recálculo |
| `auditoria` | Histórico de operações relevantes e autoria |

As entidades `tarefas`, `perdas` e `auditoria` ainda precisam ser detalhadas quando as respectivas funcionalidades forem priorizadas.

### 3.2. Relacionamentos principais

```text
USUARIO (1) ───── possui ─────> (N) HORTA
HORTA (1) ───── contém ───────> (N) PLANEJAMENTO
MODELO_CULTIVO (1) ───────────> (N) PLANEJAMENTO
PLANEJAMENTO (1) ─────────────> (N) TAREFA
PLANEJAMENTO (1) ─────────────> (N) PERDA
```

O relacionamento entre usuário e horta é obrigatório para impedir que um usuário acesse ou altere dados de outra pessoa.

## 4. Engenharia reversa do sistema legado

O de-para abaixo é uma hipótese de mapeamento do domínio legado e deverá ser validado contra os arquivos `.TPS`, o manual técnico e os responsáveis pelo sistema original antes de qualquer migração.

| Arquivo legado | Responsabilidade identificada | Entidade alvo |
| :--- | :--- | :--- |
| `MODELO.TPS` | Modelos botânicos, espaçamentos, produtividade e ciclos | `modelos_cultivo` |
| `HORTA.TPS` | Hortas, propriedades e observações | `hortas` |
| `CULTURA.TPS` | Relação entre horta, cultura, demanda e início | `planejamentos` |
| `Perfil.TPS` | Preferências e identificação do perfil | `usuarios` e configurações da horta |

Não deve ser realizada migração automática sem validar campos, unidades, codificação, chaves e regras de negócio do formato original.

## 5. Formalização do motor agronômico

As equações abaixo são uma especificação inicial. Cada fórmula deverá ter testes automatizados com exemplos reais e unidades explicitamente documentadas.

1. **Ocupação temporal do canteiro:**

   `S_ocupacao = semanas_desenvolvimento + semanas_colheita + semanas_limpeza`

2. **Densidade agronômica:**

   `D = 1 / (espacamento_horizontal_m × espacamento_vertical_m)`

3. **Capacidade de um canteiro:**

   `C = (largura_padrao_m × comprimento_padrao_m) × D`

4. **Demanda bruta semanal:**

   `D_bruta = demanda_semanal_desejada / taxa_aproveitamento`

5. **Canteiros a semear por semana:**

   `N_semana = teto(D_bruta / C)`

6. **Total de canteiros:**

   `total_canteiros = N_semana × S_ocupacao`

7. **Área total de canteiros:**

   `area_canteiros_m2 = total_canteiros × (largura_padrao_m × comprimento_padrao_m)`

### 5.1. Regras que ainda precisam ser fechadas

- diferença entre produção por planta e demanda em kg, unidades ou maços;
- significado exato de `taxa_aproveitamento`;
- tratamento do período de sementeira;
- reserva de circulação;
- cálculo de água por cultura e por fase;
- limites mínimos e máximos dos parâmetros;
- arredondamento de plantas, canteiros e áreas;
- comportamento quando a taxa de aproveitamento for zero ou inválida.

## 6. Modelo relacional inicial

### 6.1. `hortas`

| Tipo | Coluna | Chave | Descrição |
| :--- | :--- | :--- | :--- |
| UUID | `id` | PK | Identificador da horta |
| UUID | `usuario_id` | FK | Usuário proprietário |
| varchar | `nome` | | Nome da horta |
| numeric | `largura_padrao_m` | | Largura do canteiro |
| numeric | `comprimento_padrao_m` | | Comprimento do canteiro |
| text | `observacoes` | | Observações gerais |
| timestamptz | `criado_em` | | Data de criação |

### 6.2. `modelos_cultivo`

| Tipo | Coluna | Descrição |
| :--- | :--- | :--- |
| UUID | `id` | Identificador do modelo |
| varchar | `nome_modelo` | Nome da cultura/cultivar |
| numeric | `espacamento_horizontal_m` | Espaçamento entre linhas |
| numeric | `espacamento_vertical_m` | Espaçamento entre plantas |
| numeric | `producao_por_planta` | Produção média e sua unidade |
| varchar | `unidade_producao` | kg, unidade, cabeça, maço etc. |
| numeric | `taxa_aproveitamento` | Valor entre 0 e 1 |
| integer | `semanas_sementeira` | Duração da sementeira |
| integer | `semanas_desenvolvimento` | Desenvolvimento no canteiro |
| integer | `semanas_colheita` | Período de colheita |
| integer | `semanas_limpeza` | Limpeza/preparo |

### 6.3. `planejamentos`

| Tipo | Coluna | Descrição |
| :--- | :--- | :--- |
| UUID | `id` | Identificador do planejamento |
| UUID | `horta_id` | Horta relacionada |
| UUID | `modelo_id` | Modelo de cultivo relacionado |
| numeric | `demanda_semanal` | Meta e unidade correspondente |
| date | `data_inicio_semeadura` | Início do ciclo |
| integer | `canteiros_semanais` | Canteiros por semana |
| integer | `total_canteiros` | Total necessário |
| numeric | `area_total_m2` | Área calculada |
| varchar | `status` | Estado do planejamento |
| timestamptz | `criado_em` | Data de criação |

## 7. Referências de implementação

- `backend/pom.xml`: dependências e versão do backend;
- `backend/src/main/java`: API, autenticação e domínio atualmente implementados;
- `backend/src/main/resources/application.yml`: configuração da aplicação;
- `docker-compose.yml`: serviços, PostgreSQL, rede e volumes;
- `frontend/package.json`: scripts e dependências atuais do frontend;
- `README.md`: visão geral e estrutura do repositório.

Este documento deve ser atualizado sempre que a stack, o modelo de dados ou uma decisão arquitetural for alterada.

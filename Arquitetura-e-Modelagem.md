# Arquitetura Geral e Modelagem de Dados

Este documento formaliza a arquitetura técnica, a esteira de engenharia reversa e a modelagem relacional de dados para a modernização do software Horta Fácil 1.5 (projeto acadêmico original de 2009/2011 da UFLA/UFSJ, financiado por FAPEMIG, CNPq e CAPES). O objetivo é substituir a arquitetura legada desktop mono-usuário por uma solução web desacoplada, responsiva, auditável e conteinerizada.

## 1. Visão Geral da Arquitetura do Sistema
A nova solução adota uma arquitetura em Três Camadas Desacopladas (Client-Server / API-First), garantindo independência de tecnologias entre a interface de usuário, o motor agronômico de cálculo e o armazenamento relacional[cite: 7].

### 1.1. Descrição das Camadas
*   **Camada de Apresentação (Frontend):** Interface web responsiva focada no agricultor familiar e gestor de hortas escolares/comunitárias[cite: 7]. Substitui os formulários nativos do Clarion por telas interativas com catálogo botânico, formulários de dimensionamento guiados e visualização em calendário semanal[cite: 7]. Stack baseada em Single Page Application (SPA/PWA) usando React, TypeScript, Tailwind CSS e Lucide[cite: 7].
*   **Camada de Aplicação (Backend):** API RESTful com desacoplamento rigoroso entre as regras de negócio agronômicas e a persistência em banco[cite: 7]. Contém validadores de esquema e testes unitários automatizados para assegurar a fidelidade matemática das equações de escalonamento[cite: 7]. Suporta implementação via Node.js (Express) ou Python (FastAPI + Pydantic)[cite: 7].
*   **Camada de Persistência (Banco de Dados):** Instância PostgreSQL (versão 16) substituindo o formato binário fechado TopSpeed (.TPS) do ecossistema Clarion, oferecendo garantias ACID, integridade referencial e auditoria transacional[cite: 7]. Utiliza volume Docker para persistência estruturada em 3ª Forma Normal (3FN)[cite: 7].

## 2. Engenharia Reversa e De-Para dos Dados Legados
A auditoria estrutural e a extração dos cabeçalhos binários proprietários do Clarion revelaram a seguinte correspondência entre o sistema legado e o novo banco relacional[cite: 7]:

| Arquivo Legado (.TPS) | Papel no Software Clarion (2009) | Nova Tabela (PostgreSQL) | Responsabilidade no Domínio Moderno |
| :--- | :--- | :--- | :--- |
| **MODELO.TPS** | Modelos de cultivo botânicos, espaçamentos, produtividade e ciclos fenológicos em semanas[cite: 7]. | `modelos_cultivo` | Catálogo oficial de parâmetros agronômicos de referência para dimensionamento[cite: 7]. |
| **HORTA.TPS** | Cadastro de propriedades, nomes de hortas, descrições e observações gerais[cite: 7]. | `hortas` | Registro das unidades produtivas e definição de dimensões padrão dos canteiros (largura e comprimento)[cite: 7]. |
| **CULTURA.TPS** | Tabela associativa relacionando horta, modelo agronômico, demanda semanal e data de início[cite: 7]. | `planejamentos` | Mapeamento operacional da colheita contínua: metas semanais, cálculos de canteiros e cronograma[cite: 7]. |
| **Perfil.TPS** | Identificador de perfil e preferências do usuário[cite: 7]. | `perfis_configuracao` | Armazenamento de preferências operacionais, margens de perda regionais e parâmetros de irrigação[cite: 7]. |

## 3. Formalização Matemática do Motor Agronômico de Cálculo
O serviço de dimensionamento semanal contínuo (*Escalonamento Service*) traduz a pesquisa acadêmica de 2009 e os dados do manual técnico através das seguintes equações determinísticas[cite: 7]:

1.  **Ocupação Temporal Contínua do Canteiro ($S_{ocupacao}$ em semanas):**
    $$S_{ocupacao} = semanas\_desenvolvimento + semanas\_colheita + semanas\_limpeza$$
[cite: 7]
2.  **Densidade Agronômica ($D$ em plantas/m²):**
    $$D = 1 / (espacamento\_horizontal\_m \times espacamento\_vertical\_m)$$
[cite: 7]
3.  **Capacidade Produtiva de 1 Canteiro Padrão ($C$ em plantas):**
    $$C = (largura\_padrao\_m \times comprimento\_padrao\_m) \times D$$
[cite: 7]
4.  **Demanda Bruta Semanal com Fator de Perda Comercial ($D_{bruta}$):**
    $$D_{bruta} = demanda\_semanal\_desejada / taxa\_comercializacao$$
[cite: 7]
5.  **Canteiros a Semear por Semana ($N_{semana}$):**
    $$N_{semana} = \lceil D_{bruta} / C \rceil$$
[cite: 7]
6.  **Total de Canteiros Necessários na Horta para Safra Ininterrupta:**
    $$Total\_Canteiros = N_{semana} \times S_{ocupacao}$$
[cite: 7]
7.  **Área Total Ocupada (m²):**
    $$Area\_Total = Total\_Canteiros \times (largura\_padrao\_m \times comprimento\_padrao\_m)$$
[cite: 7]

## 4. Modelo Relacional de Dados
O diagrama entidade-relacionamento abaixo formaliza a estrutura relacional normalizada (3FN) que substitui os arquivos binários TopSpeed (.TPS) do sistema legado. As três entidades principais — **HORTAS**, **MODELOS_CULTIVO** e **PLANEJAMENTOS** — refletem o de-para descrito na Seção 2.

### 4.1. Tabela `HORTAS`
Registro das unidades produtivas com dimensões padrão dos canteiros.

| Tipo | Coluna | Chave | Descrição |
| :--- | :--- | :--- | :--- |
| `int` | `id` | PK | Identificador único da horta |
| `string` | `nome` | | Nome da horta/área |
| `numeric` | `largura_padrao_m` | | Largura do canteiro (ex: 1.0m) |
| `numeric` | `comprimento_padrao_m` | | Comprimento do canteiro (ex: 10.0m) |
| `text` | `observacoes` | | Observações gerais |
| `timestamp` | `criado_em` | | Data de criação do registro |

### 4.2. Tabela `MODELOS_CULTIVO`
Catálogo oficial de parâmetros agronômicos de referência para dimensionamento.

| Tipo | Coluna | Chave | Descrição |
| :--- | :--- | :--- | :--- |
| `int` | `id` | PK | Identificador único do modelo |
| `string` | `nome_modelo` | | Abobrinha Caserta, Alface lisa… |
| `string` | `cultura_cultivar` | | Espécie/Cultivar botânica |
| `numeric` | `espacamento_horizontal_m` | | Distância entre linhas |
| `numeric` | `espacamento_vertical_m` | | Distância entre plantas |
| `numeric` | `producao_por_planta` | | Produção média |
| `string` | `unidade_producao` | | kg, cabeças, maços |
| `numeric` | `taxa_comercializacao` | | Fator de aproveitamento (ex: 0.8) |
| `int` | `semanas_sementeira` | | Ciclo em sementeira |
| `int` | `semanas_desenvolvimento` | | Ciclo no canteiro |
| `int` | `semanas_colheita` | | Período colheita ativa |
| `int` | `semanas_limpeza` | | Tempo de pousio/limpeza |

### 4.3. Tabela `PLANEJAMENTOS`
Mapeamento operacional da colheita contínua: metas semanais, cálculos de canteiros e cronograma.

| Tipo | Coluna | Chave | Descrição |
| :--- | :--- | :--- | :--- |
| `int` | `id` | PK | Identificador único do planejamento |
| `int` | `horta_id` | FK | Chave para HORTAS |
| `int` | `modelo_id` | FK | Chave para MODELOS_CULTIVO |
| `numeric` | `demanda_semanal_unidades` | | Meta de colheita/semana |
| `date` | `data_inicio_semeadura` | | Início do ciclo |
| `numeric` | `canteiros_semanais` | | Canteiros a semear por semana |
| `numeric` | `total_canteiros` | | Total de canteiros contínuos |
| `numeric` | `area_total_m2` | | Área total em m² |
| `numeric` | `lamina_agua_diaria_mm` | | Demanda hídrica (ex: 5mm) |
| `string` | `status` | | ATIVO / CONCLUIDO |
| `timestamp` | `criado_em` | | Data de criação do registro |

### 4.4. Relacionamentos

```
HORTAS (1) ──── possui ────> (N) PLANEJAMENTOS
MODELOS_CULTIVO (1) ── utilizado em ──> (N) PLANEJAMENTOS
```

- Uma **HORTA** possui zero ou mais **PLANEJAMENTOS** (`horta_id` FK).
- Um **MODELO DE CULTIVO** é utilizado em zero ou mais **PLANEJAMENTOS** (`modelo_id` FK).
- Cada **PLANEJAMENTO** pertence a exatamente uma **HORTA** e referencia exatamente um **MODELO DE CULTIVO**.

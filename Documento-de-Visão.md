# Documento de Visão do Projeto

> **Status:** visão do produto em evolução  
> **Última revisão:** 29/09/2026

## 1. Introdução

### 1.1 Contexto
O planejamento e a gestão da produção agrícola em pequenas propriedades e Unidades Educativas de Produção (UEPs) ainda dependem fortemente de métodos manuais, como fichas em papel e planilhas informais. A ausência de uma ferramenta digital acessível no campo gera desorganização no escalonamento dos plantios, perda de prazos ideais de colheita e estimativas imprecisas de uso de água e área física. O software *Horta Fácil* original (desenvolvido por pesquisadores da UFLA/UFSJ por volta de 2010/2011) resolveu a lógica matemática do escalonamento agrícola, mas permaneceu como uma aplicação desktop legada e defasada para o uso moderno.

### 1.2 Visão Geral da Solução
Este projeto visa desenvolver a versão modernizada do **Horta Fácil**, uma plataforma Web/PWA focada na otimização e automação do planejamento agrícola contínuo. A ferramenta substituirá fichas de papel por uma experiência digital com visualização em Kanban para tarefas diárias, cálculo automático de canteiros e módulos, previsão de colheita, estimativa de consumo hídrico e operação *offline-first* para uso direto no canteiro sem dependência de sinal de internet.

---

## 2. Objetivos do Projeto

### 2.1 Objetivo Geral
Desenvolver uma plataforma web responsiva de escalonamento e gestão de hortas que automatize cálculos agronômicos, organize tarefas de campo em fluxo visual Kanban e assegure o registro de atividades mesmo sem conexão à internet.

### 2.2 Metas Específicas (Estrutura SMART)

| Critério | Descrição |
| :--- | :--- |
| **Específico** | Implementar um motor de escalonamento agrícola que processe metas de produção periódica e calcule automaticamente módulos, área total e janelas de semeadura. |
| **Mensurável** | Atingir 100% de sincronização dos dados coletados offline no momento do restabelecimento de rede no dispositivo. |
| **Atingível** | Entregar um MVP funcional no prazo de 6 meses, estruturado em Sprints iterativas gerenciadas via GitHub Projects. |
| **Relevante** | Eliminar a dependência de anotações físicas e mitigar quebras no fornecimento contínuo de hortaliças para pequenos produtores e UEPs. |
| **Temporal** | Finalizar documentação e protótipos da 1ª Unidade, concluindo o MVP validado com usuários até o fim do 5º mês. |

---

## 3. Escopo do Projeto

### 3.1 Escopo Incluído
* **Cadastro de Culturas e Parâmetros:** Parametrização de espécies com ciclos fenológicos completos (formação de mudas, desenvolvimento vegetativo, colheita e pousio/limpeza) e espaçamentos.
* **Motor de Escalonamento Agrícola:** Dimensionamento automático de canteiros, reserva de circulação e estimativa de demanda hídrica diária.
* **Painel Operacional (Kanban):** Interface diária e semanal para acompanhamento e atualização de status de tarefas no campo.
* **Suporte Offline-First (PWA):** Persistência de dados local no dispositivo com sincronização em background.
* **Ajuste Dinâmico por Perdas:** Registro de quebras de safra ou pragas com recálculo automático de ciclos subsequentes.

### 3.2 Escopo Não Incluído (Fora de Escopo)
* **Gestão Fiscal e Vendas:** Módulos de frente de caixa, faturamento ou emissão de notas fiscais eletrônicas.
* **Automação via Hardware (IoT):** Controle físico de atuadores, bombas de irrigação ou leitura de sensores em tempo real.
* **Integração com ERPs Corporativos:** Conexão direta com sistemas de grande porte do agronegócio.

---

## 4. Considerações Finais

A modernização do **Horta Fácil** preserva a inteligência agronômica original ao mesmo tempo em que adota padrões modernos de engenharia de software para atender o contexto real do campo. A combinação entre automação de cálculos, interface operacional ágil e suporte offline confere robustez e viabilidade prática à plataforma.

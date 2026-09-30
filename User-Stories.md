# 📋 User Stories — Horta Fácil

Este documento reúne as **User Stories** e seus respectivos **Critérios de Aceite** do Horta Fácil.

> **Importante:** uma User Story documentada não significa que a funcionalidade já foi implementada. O status de cada história deve ser controlado no backlog do projeto e validado por testes ou evidências.

## Organização do backlog

As histórias devem receber, além do ID:

- prioridade: **MVP**, **Próxima versão** ou **Futuro**;
- status: **Não iniciada**, **Em desenvolvimento**, **Em revisão** ou **Concluída**;
- dependências técnicas ou de negócio;
- evidência de aceite, como teste, endpoint, tela ou demonstração.

A numeração atual preserva os IDs já utilizados. A ausência da US-30 deve ser resolvida mantendo o ID reservado explicitamente ou renumerando as histórias com registro da decisão; não se deve criar uma história nova sem confirmar o requisito correspondente.

---

## Índice

| ID | User Story |
|---|---|
| [US-01](#us-01-dimensionamento-automático) | Dimensionamento Automático |
| [US-02](#us-02-calendário-de-cultivo-detalhado) | Calendário de Cultivo Detalhado |
| [US-03](#us-03-edição-de-modelos-de-cultivo) | Edição de Modelos de Cultivo |
| [US-04](#us-04-estimativa-de-área-e-consumo-de-água) | Estimativa de Área e Consumo de Água |
| [US-05](#us-05-múltiplas-espécies-na-mesma-horta) | Múltiplas Espécies na Mesma Horta |
| [US-06](#us-06-exportação-e-impressão-de-relatórios) | Exportação e Impressão de Relatórios |
| [US-07](#us-07-visualização-dinâmica-prévia) | Visualização Dinâmica Prévia |
| [US-08](#us-08-gerenciamento-de-múltiplos-projetos) | Gerenciamento de Múltiplos Projetos |
| [US-09](#us-09-ajuda-contextual-e-tooltips) | Ajuda Contextual e Tooltips |
| [US-10](#us-10-tutorial-de-integração-onboarding) | Tutorial de Integração (Onboarding) |
| [US-11](#us-11-relatórios-administrativos-e-cadastrais) | Relatórios Administrativos e Cadastrais |
| [US-12](#us-12-filtro-e-recorte-temporal-do-calendário) | Filtro e Recorte Temporal do Calendário |
| [US-13](#us-13-definição-da-data-de-início-de-cultivo-por-espécie) | Definição da Data de Início de Cultivo por Espécie |
| [US-14](#us-14-atualização-do-software-via-internet) | Atualização do Software via Internet |
| [US-15](#us-15-acesso-às-informações-institucionais-do-sistema) | Acesso às Informações Institucionais do Sistema |
| [US-16](#us-16-configuração-de-unidades-de-comercialização-e-aproveitamento) | Configuração de Unidades de Comercialização e Aproveitamento |
| [US-17](#us-17-calibração-de-produtividade-por-acompanhamento-de-colheita) | Calibração de Produtividade por Acompanhamento de Colheita |
| [US-18](#us-18-especificação-da-cultivar-no-modelo-de-cultivo) | Especificação da Cultivar no Modelo de Cultivo |
| [US-19](#us-19-instalação-e-execução-local-offline) | Instalação e Execução Local (Offline) |
| [US-20](#us-20-acesso-gratuito-e-download-oficial) | Acesso Gratuito e Download Oficial |
| [US-21](#us-21-cadastro-de-nova-conta-sign-up) | Cadastro de Nova Conta (Sign Up) |
| [US-22](#us-22-autenticação-de-usuário-login) | Autenticação de Usuário (Login) |
| [US-23](#us-23-recuperação-de-senha-forgot-password) | Recuperação de Senha (Forgot Password) |
| [US-24](#us-24-encerramento-de-sessão-logout) | Encerramento de Sessão (Logout) |
| [US-25](#us-25-login-social-sso---single-sign-on) | Login Social (SSO - Single Sign-On) |
| [US-26](#us-26-alteração-de-senha-de-usuário-logado) | Alteração de Senha de Usuário Logado |
| [US-27](#us-27-bloqueio-temporário-de-conta-proteção-contra-força-bruta) | Bloqueio Temporário de Conta (Proteção contra Força Bruta) |
| [US-28](#us-28-autenticação-de-dois-fatores-2fa--mfa) | Autenticação de Dois Fatores (2FA / MFA) |
| [US-29](#us-29-gerenciamento-de-sessões-ativas) | Gerenciamento de Sessões Ativas |
| [US-31](#us-31-encerramento-automático-por-inatividade-session-timeout) | Encerramento Automático por Inatividade (Session Timeout) |
| [US-32](#us-32-exclusão-definitiva-de-conta-e-dados-compliance-lgpd) | Exclusão Definitiva de Conta e Dados (Compliance LGPD) |
| [US-33](#us-33-validação-contra-robôs-e-spam-captcha) | Validação contra Robôs e Spam (CAPTCHA) |

---

## US-01: Dimensionamento Automático

**Como um(a)** horticultor(a),
**eu quero** calcular automaticamente a dimensão da área e o número de módulos de cultivo a partir da minha meta de produção semanal,
**para** evitar a ocorrência de excessos ou falta de produtos hortícolas ao longo do tempo.

### Critérios de Aceite

- [ ] O usuário pode inserir a meta de produção semanal desejada para uma hortaliça específica ao planejar a horta.
- [ ] O sistema exibe o número de módulos necessários para atingir a produção indicada.
- [ ] O sistema exibe a dimensão exata da área (em metros quadrados) para cada módulo de cultivo.
- [ ] Os resultados consideram automaticamente o ciclo fenológico, o espaçamento e a produtividade da hortaliça armazenados no banco de dados.

---

## US-02: Calendário de Cultivo Detalhado

**Como um(a)** extensionista rural,
**eu quero** gerar um calendário de cultivo detalhado,
**para** visualizar as tarefas semanais de manejo a serem realizadas em cada módulo da horta.

### Critérios de Aceite

- [ ] O usuário pode gerar e visualizar um calendário a partir da horta dimensionada.
- [ ] O calendário indica o status e as tarefas (como semeadura, desenvolvimento, colheita e limpeza/preparo) semana após semana para cada módulo.
- [ ] O calendário sincroniza automaticamente as fases de formação de mudas com a disponibilidade da área para o transplantio definitivo.
- [ ] O sistema ajusta os períodos de limpeza e preparo do solo para otimizar o escalonamento, evitando lacunas na produção.

---

## US-03: Edição de Modelos de Cultivo

**Como um(a)** usuário(a) do sistema,
**eu quero** editar os modelos de cultivo no banco de dados, modificando ciclo fenológico, espaçamento e produtividade esperada,
**para** fornecer dados realistas e adaptados às condições locais específicas da minha região.

### Critérios de Aceite

- [ ] O usuário pode acessar a lista de modelos de cultivo e selecionar uma hortaliça para edição.
- [ ] O usuário pode alterar os valores de espaçamento recomendado, duração do ciclo fenológico, semanas de colheita e produtividade.
- [ ] O sistema salva as alterações e utiliza os novos dados para todos os futuros cálculos de dimensionamento que incluam aquela hortaliça.

---

## US-04: Estimativa de Área e Consumo de Água

**Como um(a)** produtor(a) familiar,
**eu quero** estimar a área total da horta e o consumo de água,
**para** garantir que o projeto dimensionado seja viável em relação aos recursos físicos e naturais disponíveis na propriedade.

### Critérios de Aceite

- [ ] O relatório de dimensionamento apresenta a estimativa da área total necessária para o cultivo.
- [ ] A área total calculada inclui o espaço destinado à circulação de pessoas na horta.
- [ ] O relatório exibe uma estimativa do volume de água necessário para o projeto em metros cúbicos por mês ou litros por dia.

---

## US-05: Múltiplas Espécies na Mesma Horta

**Como um(a)** administrador(a) de horta,
**eu quero** inserir uma quantidade variável de diferentes espécies de hortaliças em uma mesma área cadastrada,
**para** gerenciar e escalonar simultaneamente um cultivo diversificado.

### Critérios de Aceite

- [ ] O usuário pode adicionar múltiplas espécies de hortaliças ao projeto de uma única horta.
- [ ] O sistema processa o cálculo de módulos e áreas individualmente para cada cultura adicionada.
- [ ] Culturas com períodos prolongados de colheita (como a abobrinha) recebem um intervalo de semeadura ajustado proporcionalmente em relação ao período de colheita.

---

## US-06: Exportação e Impressão de Relatórios

**Como um(a)** educador(a) ou líder comunitário(a),
**eu quero** imprimir os relatórios de dimensionamento e calendário ou salvá-los em formato PDF,
**para** facilitar a difusão digital das informações entre as pessoas envolvidas no trabalho diário.

### Critérios de Aceite

- [ ] O usuário pode enviar os relatórios de dimensionamento e calendário para qualquer impressora configurada no ambiente Windows.
- [ ] O usuário tem a opção de salvar os relatórios de saída em arquivos no formato PDF.

---

## US-07: Visualização Dinâmica Prévia

**Como um(a)** técnico(a) olerícola,
**eu quero** visualizar dinamicamente uma prévia do escalonamento e de seu respectivo calendário no primeiro menu do software,
**para** validar rapidamente as definições do projeto antes de gerar os documentos finais.

### Critérios de Aceite

- [ ] O usuário pode visualizar os resultados prévios do escalonamento diretamente na interface de gerenciamento de hortas.
- [ ] O usuário pode visualizar uma prévia do calendário de cultivo correspondente na mesma interface de gerenciamento.
- [ ] As prévias são atualizadas imediatamente quando novas hortaliças são incluídas no planejamento da horta.

---

## US-08: Gerenciamento de Múltiplos Projetos

**Como um(a)** extensionista rural,
**eu quero** criar e gerenciar múltiplas hortas individualizadas, nomeando-as e descrevendo-as separadamente,
**para** poder atender e organizar projetos de diferentes agricultores ou comunidades no mesmo software.

### Critérios de Aceite

- [ ] O usuário pode clicar na opção "Gerenciar hortas" no primeiro menu e selecionar "Incluir" para criar um novo projeto.
- [ ] O usuário deve preencher os campos obrigatórios "Nome" e "Descrição" para registrar a nova horta.
- [ ] O sistema salva cada horta de forma independente, permitindo o gerenciamento simultâneo de vários projetos.

---

## US-09: Ajuda Contextual e Tooltips

**Como um(a)** usuário(a) leigo(a) ou pouco especializado(a),
**eu quero** acessar um manual de ajuda e visualizar dicas interativas,
**para** entender como preencher os parâmetros corretamente sem necessitar de suporte técnico externo.

### Critérios de Aceite

- [ ] O usuário pode pressionar a tecla F1 em qualquer janela aberta para exibir a página do manual de ajuda correspondente àquela tela específica.
- [ ] O sistema exibe sugestões explicativas flutuantes (tooltips) quando o usuário mantém o cursor por poucos segundos sobre qualquer campo de formulário.
- [ ] O usuário pode acessar o manual de ajuda completo através do terceiro grande menu do sistema.

---

## US-10: Tutorial de Integração (Onboarding)

**Como um(a)** novo(a) usuário(a),
**eu quero** ter a opção de realizar um tutorial de uso interativo,
**para** aprender rapidamente os passos básicos de criação e dimensionamento logo no meu primeiro acesso.

### Critérios de Aceite

- [ ] O sistema exibe a opção de realizar um tutorial prático quando a tela inicial é aberta.
- [ ] O usuário tem a liberdade de realizar o tutorial completo ou ignorá-lo para ir direto à criação da horta.

---

## US-11: Relatórios Administrativos e Cadastrais

**Como um(a)** administrador(a) do sistema,
**eu quero** gerar listagens gerais das minhas hortas e dos modelos de cultivo,
**para** manter o controle e o registro de todos os cadastros e modificações feitas no banco de dados ao longo do tempo.

### Critérios de Aceite

- [ ] O usuário pode acessar o segundo menu e visualizar uma listagem consolidada de todas as hortas individualizadas cadastradas.
- [ ] O usuário pode gerar uma listagem completa com todos os modelos de cultivo presentes no banco de dados.
- [ ] O usuário pode imprimir essas listagens ou exportá-las em formato PDF.

---

## US-12: Filtro e Recorte Temporal do Calendário

**Como um(a)** usuário(a) do sistema,
**eu quero** definir a data de início e o número de semanas a serem exibidas no calendário de cultivo,
**para** focar a visualização e impressão apenas no período de tempo que me interessa planejar no momento.

### Critérios de Aceite

- [ ] Ao gerar o relatório do calendário de cultivo, o usuário deve selecionar a horta de interesse e clicar em "Selecionar".
- [ ] O sistema deve solicitar que o usuário defina a data exata de início para a exibição daquela parte específica do calendário.
- [ ] O usuário deve poder especificar o número de semanas que deseja exibir a partir da data de início definida.

---

## US-13: Definição da Data de Início de Cultivo por Espécie

**Como um(a)** horticultor(a),
**eu quero** definir a data de início do cultivo específica para cada hortaliça adicionada,
**para** que o cronograma de plantio e colheita comece no momento climático ou estratégico mais adequado para aquela cultura.

### Critérios de Aceite

- [ ] Ao clicar no botão "Incluir" para adicionar uma hortaliça à horta, o usuário deve selecionar o modelo de cultivo e informar obrigatoriamente a data de início do cultivo.
- [ ] O sistema deve calcular o cronograma de atividades daquela hortaliça específica tomando como ponto de partida a data definida pelo usuário.

---

## US-14: Atualização do Software via Internet

**Como um(a)** usuário(a) do sistema,
**eu quero** buscar atualizações do software via internet,
**para** garantir que eu tenha acesso rápido às últimas melhorias e às novas versões disponibilizadas pela equipe de desenvolvimento.

### Critérios de Aceite

- [ ] O sistema deve possuir um buscador de atualizações integrado que funcione via internet.
- [ ] O usuário pode baixar e instalar as atualizações lançadas no site oficial de forma simplificada a partir do computador.

---

## US-15: Acesso às Informações Institucionais do Sistema

**Como um(a)** usuário(a) do sistema,
**eu quero** acessar uma seção dedicada às informações sobre o software no terceiro grande menu,
**para** conhecer os desenvolvedores, a versão atual e as instituições apoiadoras do projeto.

### Critérios de Aceite

- [ ] O usuário pode acessar o terceiro menu principal para visualizar as informações institucionais do software.
- [ ] A tela exibe os créditos e dados sobre o projeto Horta Fácil.

---

## US-16: Configuração de Unidades de Comercialização e Aproveitamento

**Como um(a)** horticultor(a) focado(a) em vendas,
**eu quero** definir informações secundárias como a unidade de comercialização (ex: unidades, maços, cabeças, kg) e a taxa de aproveitamento no modelo de cultivo,
**para** que o planejamento do volume semanal esteja alinhado com a forma como eu vendo o meu produto no mercado.

### Critérios de Aceite

- [ ] O usuário pode acessar e editar os parâmetros de "unidade de comercialização" dentro de cada modelo de cultivo no banco de dados.
- [ ] O usuário pode informar o índice de "aproveitamento" da cultura (descontando perdas estimadas) nos modelos de cultivo.
- [ ] As informações configuradas refletem nos relatórios gerados e no dimensionamento da meta semanal de produção.

---

## US-17: Calibração de Produtividade por Acompanhamento de Colheita

**Como um(a)** produtor(a) em processo de adaptação,
**eu quero** poder ajustar percentualmente a produtividade esperada de uma cultura após as primeiras colheitas semanais,
**para** calibrar os cálculos dos próximos ciclos caso o rendimento real local seja diferente do estimado inicialmente.

### Critérios de Aceite

- [ ] O usuário pode acessar a área "Gerenciar modelos de cultivo" para recalibrar a produtividade esperada de uma cultura após o início da horta.
- [ ] Se a colheita real for inferior ou superior à estimativa padrão, o usuário pode ajustar a produtividade cadastrada na mesma proporção.
- [ ] O sistema aplica automaticamente o novo índice de produtividade reajustado nas próximas tarefas de "Limpeza/Preparo" para os ciclos futuros.

---

## US-18: Especificação da Cultivar no Modelo de Cultivo

**Como um(a)** técnico(a) agrícola,
**eu quero** registrar o nome específico da cultivar usada dentro do modelo de cultivo,
**para** garantir que o planejamento respeite as características exatas da semente que será adquirida.

### Critérios de Aceite

- [ ] O usuário pode acessar as informações inerentes a cada modelo de cultivo e editar o campo destinado à "cultivar usada".
- [ ] A identificação da cultivar fica salva no banco de dados e atrelada aos cálculos daquela hortaliça específica.

---

## US-19: Instalação e Execução Local (Offline)

**Como um(a)** produtor(a) em área rural com conectividade limitada,
**eu quero** instalar o sistema nativamente no meu computador pessoal comum,
**para** conseguir planejar e acessar os dados da minha horta sem depender de uma conexão contínua com a internet.

### Critérios de Aceite

- [ ] O usuário consegue instalar e executar o software de forma autônoma em um ambiente operacional Windows.
- [ ] As funcionalidades de criação de hortas, dimensionamento e calendário funcionam localmente, utilizando o banco de dados incluído no software sem exigir conexão externa.

---

## US-20: Acesso Gratuito e Download Oficial

**Como um(a)** agricultor(a) familiar ou estudante,
**eu quero** baixar o instalador do sistema de forma rápida e gratuita,
**para** ter acesso a uma ferramenta de planejamento sem onerar meus custos.

### Critérios de Aceite

- [ ] O usuário consegue realizar o download da versão completa do software sem custo algum através dos canais oficiais do projeto (site/download).

---

## US-21: Cadastro de Nova Conta (Sign Up)

**Como um(a)** novo(a) usuário(a),
**eu quero** criar uma conta segura no sistema,
**para** que eu possa salvar meus projetos de horta e acessá-los futuramente de qualquer dispositivo autorizado.

### Critérios de Aceite

- [ ] O sistema deve fornecer um formulário de cadastro solicitando nome, e-mail válido e senha.
- [ ] A senha deve atender a requisitos mínimos de segurança (ex: 8 caracteres, contendo letras e números).
- [ ] O sistema deve enviar um e-mail de confirmação (link ou token) para validar a propriedade do endereço de e-mail.
- [ ] Após a validação bem-sucedida, o usuário é redirecionado para a tela inicial logada do sistema.

---

## US-22: Autenticação de Usuário (Login)

**Como um(a)** usuário(a) cadastrado(a),
**eu quero** fazer login com minhas credenciais (e-mail e senha),
**para** acessar o meu ambiente restrito com minhas hortas e modelos de cultivo previamente salvos.

### Critérios de Aceite

- [ ] O usuário pode inserir seu e-mail e senha na tela inicial de autenticação.
- [ ] O sistema deve validar as credenciais e autenticar o usuário, liberando o acesso ao dashboard em caso de sucesso.
- [ ] O sistema deve exibir uma mensagem de erro genérica e clara (ex: "E-mail ou senha incorretos") em caso de falha.
- [ ] O sistema deve oferecer a opção "Lembrar-me" para manter a sessão ativa de forma segura no dispositivo.

---

## US-23: Recuperação de Senha (Forgot Password)

**Como um(a)** usuário(a) cadastrado(a),
**eu quero** solicitar a recuperação da minha senha através do meu e-mail,
**para** retomar o acesso aos meus projetos caso eu esqueça minhas credenciais.

### Critérios de Aceite

- [ ] O usuário pode acionar a opção "Esqueci minha senha" na tela de login e informar seu e-mail de cadastro.
- [ ] O sistema deve validar se o e-mail existe e enviar um link único de redefinição, seguro e com tempo de expiração (ex: válido por 1 hora).
- [ ] Ao acessar o link válido, o usuário é direcionado para uma interface onde pode definir e confirmar uma nova senha.
- [ ] O sistema deve exigir que o usuário realize um novo login após a troca da senha.

---

## US-24: Encerramento de Sessão (Logout)

**Como um(a)** usuário(a) do sistema,
**eu quero** encerrar minha sessão de forma segura (logout),
**para** proteger meus dados e evitar acessos não autorizados quando utilizar computadores compartilhados.

### Critérios de Aceite

- [ ] A opção de "Sair" ou "Logout" deve estar visível e acessível no menu de navegação de todas as telas principais do sistema.
- [ ] Ao acionar a opção, o sistema deve destruir e invalidar a sessão atual (ou token de autenticação) do usuário no servidor e no cliente.
- [ ] Após o encerramento, o usuário deve ser redirecionado imediatamente para a tela pública de login, não sendo possível voltar às páginas restritas pelo botão "Voltar" do navegador.

---

## US-25: Login Social (SSO - Single Sign-On)

**Como um(a)** usuário(a),
**eu quero** me autenticar usando minha conta do Google (ou outras plataformas),
**para** acessar o sistema mais rapidamente sem precisar criar e memorizar uma nova senha.

### Critérios de Aceite

- [ ] A tela de login deve exibir botões de autenticação para provedores externos (ex: "Continuar com o Google").
- [ ] O sistema deve solicitar autorização do provedor via protocolo seguro (como OAuth 2.0) e mapear o e-mail recebido para uma conta no Horta Fácil.
- [ ] Se for o primeiro acesso daquele e-mail através do provedor social, o sistema deve provisionar (criar) a conta automaticamente no banco de dados.
- [ ] Em caso de falha, cancelamento ou recusa de permissão no provedor, o sistema deve redirecionar de volta à tela de login com uma mensagem de erro compreensível.

---

## US-26: Alteração de Senha de Usuário Logado

**Como um(a)** usuário(a) autenticado(a),
**eu quero** alterar minha senha atual nas configurações do meu perfil,
**para** manter minha conta segura caso eu sinta necessidade de atualizar minhas credenciais.

### Critérios de Aceite

- [ ] O usuário deve ter acesso a um formulário de "Alterar Senha" dentro da área restrita de "Perfil" ou "Configurações".
- [ ] O sistema deve exigir a digitação da senha atual correta e a inserção da nova senha duas vezes (para confirmação).
- [ ] A nova senha deve passar pelas mesmas regras de validação de força (caracteres, números) definidas no cadastro inicial.
- [ ] Após a alteração com sucesso, o sistema deve disparar um e-mail de notificação para o usuário informando que a senha foi modificada.

---

## US-27: Bloqueio Temporário de Conta (Proteção contra Força Bruta)

**Como um(a)** administrador(a) do sistema,
**eu quero** que contas com múltiplas tentativas de login falhas sejam bloqueadas temporariamente,
**para** proteger os dados dos usuários contra ataques automatizados de descoberta de senha.

### Critérios de Aceite

- [ ] O sistema deve contabilizar o número de tentativas de login com senha incorreta para um mesmo endereço de e-mail.
- [ ] Ao atingir um limite predefinido (ex: 5 tentativas consecutivas falhas), a funcionalidade de login para aquele e-mail deve ser suspensa por um período de tempo (ex: 15 minutos).
- [ ] A interface deve exibir um alerta claro informando que a conta foi temporariamente bloqueada por segurança e o tempo restante para nova tentativa.
- [ ] O sistema deve enviar um e-mail de alerta de segurança ao proprietário da conta notificando sobre os acessos falhos.

---

## US-28: Autenticação de Dois Fatores (2FA / MFA)

**Como um(a)** produtor(a) ou extensionista rural preocupado(a) com o sigilo dos meus projetos,
**eu quero** ativar a autenticação de dois fatores,
**para** adicionar uma camada extra de proteção no acesso à minha conta.

### Critérios de Aceite

- [ ] O usuário pode habilitar ou desabilitar o 2FA em seu painel de configurações de segurança.
- [ ] Durante a configuração, o sistema deve exibir um QR Code para ser vinculado a aplicativos autenticadores (como Google Authenticator ou Authy) e fornecer códigos de recuperação de backup.
- [ ] Durante o fluxo de login, após a validação bem-sucedida de e-mail e senha, o sistema deve apresentar uma tela intermediária exigindo o token numérico temporário (TOTP).
- [ ] O acesso ao dashboard só deve ser concedido se o token inserido for válido e ainda não estiver expirado.

---

## US-29: Gerenciamento de Sessões Ativas

**Como um(a)** usuário(a) do sistema,
**eu quero** visualizar e desconectar sessões ativas em outros dispositivos,
**para** garantir que minha conta não permaneça logada em computadores públicos ou aparelhos que eu não utilizo mais.

### Critérios de Aceite

- [ ] A área de segurança do perfil deve listar todos os dispositivos e navegadores que possuem uma sessão ativa com a conta do usuário.
- [ ] O sistema deve exibir dados como sistema operacional, navegador, localização aproximada (via IP) e data do último acesso para cada sessão.
- [ ] O usuário deve ter um botão "Desconectar" ao lado de cada sessão listada e um botão global "Desconectar de todos os outros dispositivos".
- [ ] Ao acionar a desconexão, o token daquele dispositivo específico deve ser invalidado imediatamente no back-end.

---

## US-31: Encerramento Automático por Inatividade (Session Timeout)

**Como um(a)** administrador(a) de segurança,
**eu quero** que o sistema encerre automaticamente a sessão de usuários que ficarem inativos por um longo período,
**para** evitar que dados fiquem expostos caso um usuário esqueça o computador desbloqueado.

### Critérios de Aceite

- [ ] O sistema deve monitorar a falta de interação (cliques, digitação, rolagem) do usuário.
- [ ] Após 30 minutos (ou outro tempo parametrizado) de inatividade, o sistema deve exibir um aviso de contagem regressiva (ex: "Sua sessão irá expirar em 1 minuto").
- [ ] Se não houver resposta, o sistema destrói a sessão, realiza o logout automático e redireciona para a tela de login.

---

## US-32: Exclusão Definitiva de Conta e Dados (Compliance LGPD)

**Como um(a)** usuário(a) preocupado(a) com a privacidade,
**eu quero** poder excluir permanentemente minha conta e meus dados de projeto,
**para** exercer meu direito ao esquecimento previsto na legislação (LGPD).

### Critérios de Aceite

- [ ] A área de configurações da conta deve possuir um botão para exclusão de conta (Delete Account) na "Zona de Perigo".
- [ ] O sistema deve exigir a reautenticação (digitação da senha atual ou 2FA) como medida de segurança antes de prosseguir com a deleção.
- [ ] Após a confirmação, o sistema deve excluir de forma irreversível (ou anonimizar totalmente) os dados pessoais e os projetos vinculados ao usuário no banco de dados.
- [ ] O sistema deve enviar um último e-mail confirmando que a conta foi encerrada.

---

## US-33: Validação contra Robôs e Spam (CAPTCHA)

**Como um(a)** administrador(a) da infraestrutura,
**eu quero** que os formulários de login, cadastro e recuperação de senha exijam validação humana (CAPTCHA),
**para** evitar a criação de contas em massa e sobrecarga nos servidores por scripts automatizados.

### Critérios de Aceite

- [ ] Os formulários públicos de autenticação devem incluir um desafio CAPTCHA (visível, como imagens, ou invisível baseado em comportamento).
- [ ] O envio do formulário só deve ser processado pelo back-end se o token do CAPTCHA for validado com sucesso.
- [ ] Caso a validação falhe, o sistema recusa a requisição e exibe um erro amigável ao usuário.

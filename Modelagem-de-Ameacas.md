# Modelagem de Ameaças (Estratégia STRIDE e DREAD)

Este documento estabelece a modelagem de ameaças estruturada para o projeto, atendendo aos requisitos obrigatórios da documentação de Segurança e Privacidade. A análise combina a metodologia **STRIDE** (para categorizar as principais ameaças) com a matriz **DREAD** (para calcular o impacto e a severidade).

## 1. O que precisa ser protegido (Ativos)
Para garantir a segurança do sistema, os seguintes ativos críticos foram identificados e precisam de proteção contínua:
* **Credenciais de Autenticação:** Senhas, tokens de sessão (JWT) e chaves de API.
* **Dados Pessoais e Sensíveis:** Informações de identificação dos usuários, documentos acadêmicos ou laudos, em conformidade com as diretrizes da LGPD.
* **Banco de Dados:** Integridade e disponibilidade dos registros transacionais e cadastrais do sistema.
* **Infraestrutura e Disponibilidade:** Máquina virtual (VM), contêineres Docker e endpoints da API que sustentam o funcionamento da aplicação.

## 2. Metodologia de Avaliação (DREAD)
O impacto e a severidade de cada ameaça foram avaliados com base na matriz DREAD, gerando uma pontuação de 1 (Baixo) a 10 (Crítico) baseada em:
* **D**amage (Dano): Qual o impacto financeiro, de reputação ou de privacidade se o ataque ocorrer?
* **R**eproducibility (Reprodutibilidade): Quão fácil é reproduzir o ataque?
* **E**xploitability (Explorabilidade): Quanto conhecimento técnico é necessário para realizar o ataque?
* **A**ffected Users (Usuários Afetados): Qual a proporção de usuários impactados?
* **D**iscoverability (Descobrimento): Quão fácil é para um invasor descobrir a vulnerabilidade?

## 3. Principais ameaças, impacto e como a equipe pretende mitigar

A tabela abaixo detalha as principais ameaças categorizadas pelo modelo STRIDE, avalia o seu impacto na arquitetura e define as estratégias de como a equipe pretende mitigar cada risco.

| Categoria (STRIDE) | Principais ameaças identificadas no sistema | Impacto e Severidade (DREAD) | Como a equipe pretende mitigar |
| :--- | :--- | :--- | :--- |
| **S**poofing (Falsificação de Identidade) | Um atacante tenta se passar por um usuário legítimo utilizando credenciais roubadas ou interceptando tokens de sessão soltos. | **Impacto Alto (8/10):** Acesso não autorizado a contas compromete a privacidade e permite ações destrutivas em nome do usuário. | Implementar autenticação forte baseada em JWT com tempo de expiração curto. Armazenar senhas com hash seguro (ex: bcrypt). Forçar o uso de HTTPS e proxy reverso para proteger o tráfego. |
| **T**ampering (Adulteração de Dados) | Modificação maliciosa de requisições HTTP (ex: alterar IDs em payloads) ou injeção de scripts (XSS/SQLi) para alterar dados no banco de dados. | **Impacto Crítico (9/10):** Corrupção da integridade do banco de dados e execução de código indesejado, invalidando a confiabilidade do sistema. | Aplicar validação rigorosa de entradas em todas as rotas do backend. Utilizar ORM/Query Builders para prevenir SQL Injection e sanitizar retornos no frontend para evitar XSS. |
| **R**epudiation (Repúdio) | Um usuário (ou invasor) realiza uma ação crítica (ex: excluir um documento ou usuário) e nega ter feito isso, pois o sistema não rastreia a autoria. | **Impacto Médio (6/10):** Dificulta a auditoria, a responsabilização e a resolução de incidentes internos. | Implementar logs de auditoria para ações de escrita, alteração e deleção. Garantir que os logs identifiquem a ação, o ID do usuário, data/hora, sem expor documentos ou dados sensíveis em logs. |
| **I**nformation Disclosure (Divulgação de Informações) | Exposição de dados de saúde, acadêmicos ou documentos sensíveis por meio de endpoints desprotegidos ou mensagens de erro verbosas. | **Impacto Crítico (10/10):** Violação direta da LGPD, exposição de dados sensíveis da instituição e dos usuários, acarretando sanções legais e quebra de confiança. | Implementar autorização baseada em perfil para acesso a dados sensíveis. Omitir *stack traces* técnicos do backend nas respostas ao cliente, adotando cuidado rigoroso com mensagens de erro. |
| **D**enial of Service (Negação de Serviço) | Sobrecarga intencional dos recursos da infraestrutura (VM ou contêineres) enviando requisições em massa, tornando o sistema indisponível. | **Impacto Alto (7/10):** Indisponibilidade total da plataforma, impedindo os stakeholders de utilizarem o software real. | Configurar limites de requisição (Rate Limiting) no backend ou no proxy reverso. Garantir a segregação de recursos nos contêineres Docker para evitar que um serviço derrube o servidor inteiro. |
| **E**levation of Privilege (Elevação de Privilégio) | Um usuário comum explora brechas na autorização da API para obter acessos de perfil administrativo ou acessar dados de terceiros. | **Impacto Crítico (9/10):** Controle total sobre a base de usuários e regras de negócio, burlando restrições e controles de acesso por perfil. | Centralizar a verificação de permissões (RBAC - Role-Based Access Control) no backend de forma mandatória em todos os endpoints, sem depender do frontend para bloquear ações restritas. |

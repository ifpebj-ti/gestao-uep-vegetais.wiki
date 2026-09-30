# Modelagem de Ameaças — STRIDE, DREAD e OWASP Top 10

> **Status:** análise inicial  
> **Metodologias:** STRIDE e DREAD  
> **Última revisão:** 29/09/2026

Este documento registra os principais riscos de segurança conhecidos para o Terrarium. As mitigações classificadas como planejadas não devem ser tratadas como controles já implementados.

## 1. Ativos protegidos

- credenciais, senhas e tokens de autenticação;
- dados pessoais e dados das hortas;
- integridade dos planejamentos e parâmetros agronômicos;
- banco de dados, volumes e backups;
- API, frontend, containers e rede Docker;
- disponibilidade do ambiente.

Documentos acadêmicos, laudos e dados de saúde só devem permanecer nesta lista se forem realmente tratados pelo produto.

## 2. Metodologias

O STRIDE categoriza as ameaças em falsificação de identidade, adulteração, repúdio, divulgação de informação, negação de serviço e elevação de privilégio.

O DREAD deve ser registrado por ameaça, com uma nota de 1 a 10 para cada dimensão:

- **Damage:** dano causado;
- **Reproducibility:** facilidade de reproduzir;
- **Exploitability:** conhecimento necessário;
- **Affected users:** quantidade de usuários afetados;
- **Discoverability:** facilidade de descobrir a falha.

Quando a equipe utilizar uma nota final, deve registrar também as cinco notas que a justificam.

### 2.1. OWASP Top 10:2025

O projeto também adota o [OWASP Top 10:2025](https://top10.owasp.org/2025/) como referência para riscos de aplicações web. A lista é um documento de conscientização e não substitui testes de segurança, revisão de código ou uma auditoria completa.

O uso combinado será:

~~~
STRIDE  -> categoria da ameaça
DREAD   -> prioridade e severidade
OWASP   -> classe de risco e controles recomendados
~~~

## 3. Matriz inicial de riscos

| Categoria | Ameaça | Risco inicial | Mitigação | Situação |
| :--- | :--- | :--- | :--- | :--- |
| Spoofing | Uso de credenciais ou tokens roubados | Alto | BCrypt, expiração de token, HTTPS, proteção contra tentativas repetidas | Parcial |
| Tampering | Alteração de IDs, payloads ou dados de terceiros | Crítico | Bean Validation, autorização por recurso, consultas seguras e testes de IDOR/BOLA | Pendente |
| Repudiation | Ação crítica sem autoria rastreável | Médio | Logs de auditoria com usuário, data, ação e recurso | Pendente |
| Information Disclosure | Erros verbosos ou endpoints sem autorização | Crítico | Respostas genéricas, autorização no backend e revisão de logs | Parcial |
| Denial of Service | Muitas requisições ou payloads excessivos | Alto | Rate limiting, limites de payload e proteção no proxy | Pendente |
| Elevation of Privilege | Usuário comum obtém privilégios administrativos | Crítico | RBAC no backend e nunca aceitar papel privilegiado diretamente do cliente | Parcial |

## 4. Evidências do estado atual

- o backend utiliza BCrypt para proteger senhas;
- a autenticação utiliza JWT com expiração configurada no serviço de tokens;
- a aplicação possui papéis ADMIN e USUARIO;
- o ambiente Docker executa o backend com usuário sem privilégios de root;
- ainda não há evidência de rate limiting, auditoria, MFA, recuperação de senha ou confirmação de e-mail;
- a configuração do cadastro deve ser revisada para garantir que o papel do usuário não possa ser escolhido livremente pelo cliente.

## 5. Próximas ações

1. registrar as notas DREAD detalhadas para cada ameaça;
2. testar autenticação, autorização e acesso a recursos de outros usuários;
3. definir política de logs e auditoria;
4. implementar rate limiting para login e endpoints sensíveis;
5. revisar CORS, headers, HTTPS e armazenamento de tokens;
6. avaliar os dados tratados segundo finalidade, retenção e direitos da LGPD;
7. atualizar esta página após cada mudança relevante de arquitetura ou autenticação.

## 6. Mapeamento para o OWASP Top 10:2025

| OWASP | Aplicação no Terrarium | Controles ou evidências | Situação |
| :--- | :--- | :--- | :--- |
| **A01 — Broken Access Control** | Acesso a hortas de outros usuários, alteração de IDs e uso indevido de papéis | Autorização no backend por recurso, vínculo entre usuário e horta e testes contra IDOR/BOLA | Pendente |
| **A02 — Security Misconfiguration** | Credenciais padrão, portas expostas, CORS permissivo, Actuator e configuração por ambiente | Segredos fora do Git, portas mínimas, CORS explícito, HTTPS e revisão do Compose | Parcial |
| **A03 — Software Supply Chain Failures** | Dependências Maven/npm, imagens Docker e artefatos publicados | Lockfiles, Dependabot configurado, análise de dependências e origem confiável das imagens | Pendente |
| **A04 — Cryptographic Failures** | Proteção de senhas, JWT_SECRET, HTTPS e dados persistidos | BCrypt, segredo JWT forte por ambiente, HTTPS e política de retenção | Parcial |
| **A05 — Injection** | Payloads malformados, SQL/JPQL injection e conteúdo não confiável no frontend | Bean Validation, consultas parametrizadas, encoding de saída e testes negativos | Parcial |
| **A06 — Insecure Design** | Fluxos de offline-first, sincronização, perdas, exclusão e permissões sem regras definidas | Threat modeling, critérios de abuso, conflitos de sincronização e revisão de requisitos | Pendente |
| **A07 — Authentication Failures** | Brute force, recuperação de senha, confirmação de e-mail, MFA e expiração de sessão | Login JWT e BCrypt já existentes; rate limiting, recuperação e MFA ainda pendentes | Parcial |
| **A08 — Software or Data Integrity Failures** | Atualizações, migrações, downloads e publicação de imagens sem validação | Artefatos versionados, checks de integridade, revisão e origem confiável | Pendente |
| **A09 — Security Logging and Alerting Failures** | Ausência de auditoria ou registros insuficientes de ações críticas | Logs sem segredos, eventos de autenticação e auditoria de alterações | Pendente |
| **A10 — Mishandling of Exceptional Conditions** | Stack traces expostos, entradas inválidas, falhas de sincronização e consumo excessivo de recursos | Tratamento global de erros, respostas seguras, limites de payload e comportamento fail-safe | Parcial |

### 6.1. Critério de atualização

Cada nova funcionalidade que trate autenticação, autorização, dados pessoais, uploads, sincronização ou publicação deve indicar:

- categoria STRIDE relacionada;
- notas DREAD ou justificativa de risco;
- categoria OWASP correspondente;
- controle implementado;
- teste ou evidência de validação;
- risco residual e responsável pelo acompanhamento.

## 7. Referências

- [OWASP Top 10:2025](https://top10.owasp.org/2025/)
- [OWASP Top 10 — página do projeto](https://owasp.org/projects/Top-Ten)
- [Guia de Boas Práticas de Desenvolvimento Seguro](Guia-de-Boas-Práticas-de-Desenvolvimento-Seguro)

## 8. Modelo visual no Threat Dragon

O modelo importável combina o sistema atual com as funcionalidades planejadas de motor agronômico, calendário/Kanban, relatórios, ajuste por perdas, notificações por e-mail e OAuth. Os itens planejados aparecem identificados no diagrama e não devem ser interpretados como implementados. O escopo visual não inclui offline-first.

O arquivo está disponível em:

[Baixar modelo Threat Dragon](https://github.com/ifpebj-ti/gestao-uep-vegetais/wiki/ThreatDragonModels/terrarium/terrarium-threat-model.json)

O arquivo deve ser aberto no OWASP Threat Dragon 2.x. As ameaças permanecem como itens abertos até que os controles sejam implementados e validados.

### 8.1. Diagrama exportado

![Arquitetura atual e planejada do Terrarium](ThreatDragonModels/terrarium/arquitetura-atual-e-planejada.svg)

### 8.2. Como ler o diagrama

| Região | Elementos representados | Interpretação |
| :--- | :--- | :--- |
| Esquerda | Usuário, administrador/técnico e atacante externo | Atores que iniciam ou tentam explorar os fluxos públicos. |
| Centro | Frontend/Nginx, middleware, API e autenticação | Caminho principal de entrada, validação e processamento. |
| Centro inferior | Motor agronômico, calendário/Kanban, relatórios e ajuste por perdas | Funcionalidades planejadas; devem ser tratadas como futuras até haver implementação e evidência. |
| Direita | PostgreSQL, arquivos e logs/auditoria | Persistência, documentos gerados e rastreabilidade operacional. |
| Parte superior | E-mail e provedor OAuth/Google | Integrações externas; OAuth está explicitamente marcado como planejado. |

As setas identificam o protocolo ou o objetivo do fluxo. As linhas vermelhas e os elementos sinalizados pelo Threat Dragon indicam ameaças ainda abertas, não necessariamente vulnerabilidades já confirmadas.

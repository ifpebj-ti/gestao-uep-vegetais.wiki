# Modelagem de Ameaças — STRIDE, DREAD e OWASP Top 10

> **Status:** análise em evolução; consultar controles e riscos residuais abaixo
> **Metodologias:** STRIDE e DREAD  
> **Última revisão:** 15/12/2026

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
| Spoofing | Uso de credenciais ou tokens roubados | Alto | BCrypt, Google OAuth validado no backend, MFA configurável, rate limit e controle de sessão | Mitigado parcialmente; manter revisão de sessão e recuperação |
| Tampering | Alteração de IDs, payloads ou dados de terceiros | Crítico | Validação, autorização por recurso/UEP, consultas parametrizadas e testes de integração | Mitigado em rotas cobertas; testar novos recursos |
| Repudiation | Ação crítica sem autoria rastreável | Médio | Eventos de auditoria e histórico de fichas com ator/data conforme fluxo | Parcial; retenção depende de configuração |
| Information Disclosure | Erros verbosos ou endpoints sem autorização | Crítico | Autorização no backend, CORS/CSRF, headers, logs sanitizados e varreduras | Mitigado parcialmente; monitorar findings e rotas novas |
| Denial of Service | Muitas requisições ou payloads excessivos | Alto | Rate limiting e limites de aplicação/proxy; thresholds de carga no ambiente descartável | Parcial; k6 não é teste de saturação |
| Elevation of Privilege | Usuário comum obtém privilégios administrativos | Crítico | RBAC no backend, vínculos UEP e testes de fronteira; papel não confiado do cliente | Mitigado nas rotas cobertas; revisão contínua |

## 4. Evidências do estado atual

- o backend utiliza BCrypt para hashes de senha e valida identidade Google no servidor;
- a sessão é validada no servidor, com controle de status/versão e revogação;
- a aplicação diferencia ADMIN, PROFESSOR e ALUNO e aplica autorização conforme UEP/relacionamento;
- existem MFA, confirmação de e-mail, convites e rate limiting em fluxos aplicáveis; verifique implementação e configuração antes de assumir ativação universal;
- há histórico de alterações de ficha e auditoria administrativa; expurgo automático só é ativado com `app.audit.retention-days` maior que zero;
- CI contém testes unitários/integração e workflows CodeQL, Semgrep, ZAP e Trivy;
- observabilidade e Dockge são opcionais; Dockge tem acesso ao socket Docker e, portanto, requer restrição a administradores.

O estado detalhado dos controles e as lacunas de privacidade estão em [Segurança, Privacidade e LGPD](Seguranca-Privacidade-e-LGPD) e nos documentos canônicos `docs/security-hardening.md`, `docs/security-scanning.md` e `docs/security-privacy-lgpd.md`.

## 5. Próximas ações

1. registrar notas DREAD detalhadas em ameaças priorizadas;
2. ampliar testes de autorização e acesso cruzado em cada novo recurso;
3. definir formalmente retenção, bases legais e atendimento a titulares com o controlador/encarregado;
4. verificar findings dos workflows e atualizar dependências/imagens;
5. revalidar os controles e o risco residual após mudanças de arquitetura.

## 6. Mapeamento para o OWASP Top 10:2025

| OWASP | Aplicação no Terrarium | Controles ou evidências | Situação |
| :--- | :--- | :--- | :--- |
| **A01 — Broken Access Control** | Acesso a hortas de outros usuários, alteração de IDs e uso indevido de papéis | Autorização no backend por recurso/UEP e testes de integração/fronteira | Controles implementados nas rotas cobertas; risco residual requer testes contínuos |
| **A02 — Security Misconfiguration** | Segredos, portas expostas, CORS, Actuator e configuração por ambiente | Segredos fora do Git, CORS explícito, headers, Compose e overlays restritos | Parcial; validar configuração de cada ambiente |
| **A03 — Software Supply Chain Failures** | Dependências Maven/npm, imagens Docker e artefatos publicados | Dependabot, CodeQL, Semgrep, Trivy, lockfiles e release workflow | Parcial; manter atualização e triagem de findings |
| **A04 — Cryptographic Failures** | Proteção de senhas, JWT_SECRET, HTTPS e dados persistidos | BCrypt, segredo JWT forte por ambiente, HTTPS e política de retenção | Parcial |
| **A05 — Injection** | Payloads malformados, SQL/JPQL injection e conteúdo não confiável no frontend | Bean Validation, consultas parametrizadas, encoding de saída e testes negativos | Parcial |
| **A06 — Insecure Design** | Fluxos de offline-first, sincronização, perdas, exclusão e permissões sem regras definidas | Threat modeling, critérios de abuso, conflitos de sincronização e revisão de requisitos | Pendente |
| **A07 — Authentication Failures** | Brute force, recuperação, confirmação de e-mail, MFA e expiração de sessão | OAuth institucional validado no backend, BCrypt, MFA e rate limiting nos fluxos aplicáveis, controle de sessão | Parcial; ativação/configuração e recuperação exigem validação por ambiente |
| **A08 — Software or Data Integrity Failures** | Atualizações, migrações, downloads e publicação de imagens sem validação | Artefatos versionados, checks de integridade, revisão e origem confiável | Pendente |
| **A09 — Security Logging and Alerting Failures** | Auditoria insuficiente ou informação sensível em logs | Auditoria administrativa, histórico de ficha e observabilidade opcional sem payloads/segredos | Parcial; retenção de auditoria padrão inativa até configuração explícita |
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

O modelo importável combina o sistema atual com funcionalidades planejadas de motor agronômico, calendário/Kanban, relatórios, ajuste por perdas e notificações por e-mail. Itens planejados aparecem identificados no diagrama e não devem ser interpretados como implementados. O login institucional com Google já é validado pelo backend; a integração com provedor externo continua sendo uma dependência e deve ser entendida conforme o fluxo efetivamente representado. O escopo visual não inclui offline-first.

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
| Parte superior | E-mail e provedor Google | Integrações externas; autenticação institucional Google está implementada, enquanto outras notificações/fluxos devem ser tratados conforme a legenda de planejado no modelo. |

As setas identificam o protocolo ou o objetivo do fluxo. As linhas vermelhas e os elementos sinalizados pelo Threat Dragon indicam ameaças ainda abertas, não necessariamente vulnerabilidades já confirmadas.

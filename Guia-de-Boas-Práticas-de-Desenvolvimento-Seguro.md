# Guia de Boas Práticas de Desenvolvimento Seguro

> **Status:** guia inicial  
> **Escopo:** código, infraestrutura local, revisão de mudanças e tratamento de dados  
> **Última revisão:** 29/09/2026

Este guia define práticas mínimas para desenvolver, revisar e publicar o Horta Fácil com segurança. Ele complementa a [Modelagem de Ameaças](Modelagem-de-Ameacas) e deve ser revisado quando a arquitetura ou os dados tratados mudarem.

## 1. Princípios

- aplicar segurança desde o levantamento da Issue;
- seguir o princípio do menor privilégio;
- validar toda entrada no backend;
- não confiar em bloqueios feitos somente no frontend;
- não versionar segredos, tokens, senhas ou dados pessoais;
- manter mudanças rastreáveis por Issue e Pull Request;
- documentar controles implementados e controles ainda planejados.

## 2. Controles já identificados

| Controle | Evidência | Observação |
| :--- | :--- | :--- |
| Senhas com hash | BCryptPasswordEncoder | Implementado no backend |
| Autenticação stateless | Spring Security + JWT | Implementado inicialmente |
| Execução sem root | backend/Dockerfile | Usa o usuário appuser |
| Variáveis de ambiente | .env.example e .gitignore | Não preencher com segredos reais |
| Imagens multi-stage | Dockerfiles | Revisar imagens antes de publicar |
| Healthcheck | Docker Compose e Actuator | Não substitui autenticação/autorização |
| Revisão de mudanças | Templates de Issue e Pull Request | Deve ser aplicado em todas as alterações |

## 3. Regras de implementação

### 3.1. Entrada e autorização

- validar formato, tamanho, tipo e limites no servidor;
- usar DTOs e Bean Validation nas requisições;
- verificar autorização no backend para cada recurso;
- impedir acesso a recursos de outro usuário, inclusive quando IDs forem alterados;
- usar consultas parametrizadas ou os mecanismos seguros do JPA;
- retornar mensagens genéricas sem expor stack trace, SQL ou detalhes internos.

### 3.2. Autenticação e sessão

- armazenar senhas somente com algoritmo de hash adaptativo;
- manter o JWT_SECRET fora do Git e usar um valor diferente por ambiente;
- definir expiração, rotação e estratégia de revogação dos tokens;
- não armazenar tokens de longa duração no localStorage sem avaliação de risco;
- limitar tentativas de login e endpoints sensíveis quando essa proteção for implementada;
- nunca aceitar do cliente um papel administrativo sem uma regra de autorização independente.

### 3.3. Segredos, logs e privacidade

- não versionar .env, chaves privadas, tokens, dumps ou logs;
- não registrar senha, token, cookie ou conteúdo sensível nos logs;
- mascarar identificadores pessoais quando necessário;
- coletar somente os dados necessários para a finalidade do sistema;
- definir retenção e descarte para dados de negócio, cache e backups;
- usar HTTPS fora do ambiente local;
- restringir portas, volumes, rede Docker e acesso ao banco.

## 4. Fluxo seguro de trabalho

Antes de abrir uma Pull Request, a pessoa responsável deve:

1. relacionar a mudança a uma Issue;
2. descrever critérios de aceite e impactos de segurança;
3. verificar se a mudança trata dados pessoais, credenciais ou permissões;
4. executar os testes e o build disponíveis para a stack;
5. revisar o diff procurando segredos e dados sensíveis;
6. atualizar a documentação e o .env.example quando houver nova configuração;
7. registrar limitações ou controles ainda não implementados.

O revisor deve confirmar entrada validada, autorização no backend, tratamento seguro de erros, ausência de segredos e cobertura dos casos de falha.

## 5. Pendências de segurança

As seguintes medidas ainda precisam ser implementadas ou validadas:

- rate limiting para login e endpoints sensíveis;
- recuperação e confirmação de e-mail;
- MFA/2FA, se permanecer no escopo;
- logs de auditoria para alterações críticas;
- headers de segurança e CORS explícito;
- política de retenção e restauração de backups;
- configuração completa do Dependabot para Maven, npm, Docker e GitHub Actions;
- testes automatizados de autenticação, autorização e acesso indevido.

## 6. Incidentes

Ao identificar um segredo exposto ou vulnerabilidade:

1. não publicar detalhes exploráveis em uma Issue pública;
2. comunicar a equipe por canal privado;
3. revogar ou rotacionar a credencial comprometida;
4. preservar as evidências necessárias;
5. corrigir, testar e revisar a mudança;
6. registrar a causa e as ações preventivas após a contenção.


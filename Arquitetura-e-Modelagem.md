# Arquitetura e Modelagem

> Revisado em 15/12/2026. A documentação versionada em [`docs/`](https://github.com/ifpebj-ti/gestao-uep-vegetais/tree/main/docs) é a fonte canônica.

## Visão de alto nível

Aplicação Web/PWA composta por frontend React/TypeScript servido por Nginx, API REST em Java/Spring Boot e persistência PostgreSQL. Docker Compose organiza execução local e implantação; Caddy atua como proxy reverso no ambiente Oracle. Flyway gerencia migrations.

```text
Usuário → Frontend (Nginx/React) → API REST (Spring Boot/Security)
                                      ├→ PostgreSQL (JPA/Flyway)
                                      ├→ Google OAuth (validação de identidade)
                                      └→ serviços opcionais/externos (e-mail, observabilidade)
```

## Domínio principal

- `Usuario` e papel definem identidade e perfil; autorização é conferida no servidor.
- UEP e turma limitam o contexto pedagógico de professores e alunos.
- Canteiros e fichas de campo guardam cultura, ciclo, equipe, manejo e situação.
- Eventos e alterações de ficha permitem consultar autor, horário e campos alterados conforme os registros disponíveis.
- Fruticultura possui entidades e APIs próprias.

## Segurança e persistência

JWT/sessão, CSRF em métodos mutáveis, CORS por origens explícitas, controle de acesso por papel/UEP, PostgreSQL e migrations são detalhes implementados no código. O frontend e o `localStorage` não são fronteiras de autorização. Alguns fluxos de aluno ainda guardam dados localmente; veja [Manual de Uso](Manual-de-Uso).

## Operação e validação

CI executa testes unitários e de integração com PostgreSQL, lint/build e workflows de segurança. Observabilidade e Dockge são overlays opcionais, desabilitados por padrão. O modelo de ameaça e os procedimentos ficam em [Modelagem de Ameaças](Modelagem-de-Ameacas), [Segurança, Privacidade e LGPD](Seguranca-Privacidade-e-LGPD) e [Observabilidade e Operação](Observabilidade-e-Operacao).

## Fontes canônicas

- [`docs/product-vision.md`](https://github.com/ifpebj-ti/gestao-uep-vegetais/blob/main/docs/product-vision.md)
- [`docs/security-hardening.md`](https://github.com/ifpebj-ti/gestao-uep-vegetais/blob/main/docs/security-hardening.md)
- [`docs/security-privacy-lgpd.md`](https://github.com/ifpebj-ti/gestao-uep-vegetais/blob/main/docs/security-privacy-lgpd.md)
- [`docs/observability.md`](https://github.com/ifpebj-ti/gestao-uep-vegetais/blob/main/docs/observability.md)

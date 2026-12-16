# Guia de Boas Práticas de Desenvolvimento Seguro

> Revisto em 15/12/2026. Detalhes canônicos: [`docs/security-hardening.md`](https://github.com/ifpebj-ti/gestao-uep-vegetais/blob/main/docs/security-hardening.md), [`docs/security-scanning.md`](https://github.com/ifpebj-ti/gestao-uep-vegetais/blob/main/docs/security-scanning.md) e [`docs/security-privacy-lgpd.md`](https://github.com/ifpebj-ti/gestao-uep-vegetais/blob/main/docs/security-privacy-lgpd.md).

## Regras para contribuições

1. Validar autenticação e autorização no backend; nunca confiar no papel, UEP ou estado informado pelo navegador.
2. Manter CSRF para operações mutáveis, CORS em origens autorizadas e cabeçalhos de segurança.
3. Não registrar senha, token, cookie, payload pessoal, segredo de MFA ou credencial em logs, testes públicos ou documentação.
4. Usar migrations revisáveis e testar persistência/autorização com casos permitidos e negados.
5. Manter `.env`, dumps e dados reais fora do Git; usar fixtures sintéticas.
6. Corrigir findings de CodeQL, Semgrep, ZAP, Trivy e Dependabot por mudanças rastreáveis; não desabilitar gates para esconder falhas.
7. Atualizar documentação quando contratos, variáveis, controles ou limitações mudarem.

## Testes e revisão

Execute lint, testes, cobertura e builds indicados em [Estratégia de Testes](Estrategia-de-Testes). PRs devem usar o template, apontar uma Issue relacionada e apresentar resultados/limitações da validação.

## Modelo de ameaças

Consulte [Modelagem de Ameaças](Modelagem-de-Ameacas). Os riscos prioritários incluem uso indevido de sessão, acesso cruzado entre perfis/UEPs, exposição de dados pessoais, comprometimento de segredos, dependências/imagens vulneráveis e abuso de ferramentas operacionais com acesso ao socket Docker.

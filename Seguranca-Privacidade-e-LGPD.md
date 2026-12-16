# Segurança, Privacidade e LGPD

Este resumo aponta para [`docs/security-privacy-lgpd.md`](https://github.com/ifpebj-ti/gestao-uep-vegetais/blob/main/docs/security-privacy-lgpd.md), [`docs/security-hardening.md`](https://github.com/ifpebj-ti/gestao-uep-vegetais/blob/main/docs/security-hardening.md) e [`docs/security-scanning.md`](https://github.com/ifpebj-ti/gestao-uep-vegetais/blob/main/docs/security-scanning.md).

## Categorias técnicas identificadas

- Conta: nome, e-mail, papel, UEP, estado da conta e identificador Google.
- Autenticação: hash de senha, segredo MFA cifrado, hashes de desafios/códigos e tokens de confirmação/convite com validade e estado.
- Relações acadêmicas: turmas, professor, alunos, UEP e período letivo.
- Operação de campo: fichas, canteiros, ciclos e alterações; pode haver autoria ligada a usuário.
- Auditoria: ator/papel, ação, recurso, resultado, data/hora e request ID; valores antes/depois podem depender do tipo de evento.
- Browser: alguns registros de colheita, tarefas e histórico ainda são locais; consulte o manual para nomes e limitações.

Este é um inventário técnico parcial, não uma definição de finalidade legal ou base legal. O controlador e o encarregado de dados devem validar finalidades, minimização, canal do titular e prazos formais.

## Controles verificados no projeto

- Validação de autenticação e autorização no backend, incluindo papéis e UEP.
- CSRF ativo para operações mutáveis e CORS por origens explícitas.
- Segredos, senhas, tokens e payloads pessoais não devem entrar em logs ou documentos públicos.
- Workflows separados incluem CodeQL, Semgrep, ZAP e Trivy.
- Expurgo de auditoria só é ativado quando `app.audit.retention-days` é configurado acima de zero; o padrão é inativo.

## Lacunas e governança

O projeto **não declara conformidade integral com a LGPD**. Prazos de retenção, bases legais, política/aviso institucional e atendimento formal a direitos do titular precisam de validação pelo IFPE/controlador/encarregado. A exclusão/portabilidade automatizada permanece acompanhada pela [Issue #38](https://github.com/ifpebj-ti/gestao-uep-vegetais/issues/38); esta referência não encerra a Issue.

Incidentes ou pedidos de titulares não devem ser publicados com dados pessoais em Issues públicas; use o canal institucional definido pelo controlador.

# Manual de Uso

Consulte o manual detalhado versionado em [`docs/user-manual.md`](https://github.com/ifpebj-ti/gestao-uep-vegetais/blob/main/docs/user-manual.md). Esta página resume os fluxos e limitações principais.

## Primeiro acesso

1. Abra o endereço fornecido pela equipe do ambiente.
2. Use o login institucional disponível e conclua a validação do provedor.
3. Confirme com o responsável se o papel, status e UEP retornados estão corretos.
4. Alunos sem turma devem seguir o fluxo de entrada com o convite/código do professor.

Não compartilhe senha, token, código MFA ou link de convite. Em falha, anote horário e `X-Request-Id`, sem publicar dados pessoais.

## Perfis

| Perfil | Fluxos principais |
|---|---|
| Aluno | Consultar a UEP/turma vinculada e atividades disponíveis; editar fichas conforme vínculo e autorização do servidor |
| Professor | Acompanhar turmas, fichas e módulos da UEP atribuída; revisar registros e atividades |
| Administrador | Administrar usuários e vínculos conforme as permissões administrativas |

Os acessos concretos dependem do papel e da UEP autorizados no backend. A interface ou alterações no `localStorage` não concedem permissões.

## Limitações importantes

- Colheitas de Olericultura, tarefas e histórico de alunos identificados no manual permanecem em `localStorage`, não sincronizam entre navegadores/dispositivos e são removidos no logout.
- Fichas, canteiros e recursos suportados pela API são persistidos no PostgreSQL; não confundir esses fluxos com os registros locais listados acima.
- Ainda não há suíte automatizada E2E em navegador.
- Login Google depende de configuração válida do cliente OAuth e disponibilidade do provedor.

## Problemas comuns

- **403:** verificar conta, perfil e vínculo de UEP com o responsável; não contornar pela URL ou storage.
- **Erro de conexão:** validar disponibilidade e rede; encaminhar horário e request ID ao suporte.
- **Convite/confirmação expirado:** solicitar novo fluxo, sem reutilizar ou divulgar token antigo.

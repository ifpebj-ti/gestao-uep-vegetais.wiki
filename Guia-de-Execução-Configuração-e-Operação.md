# Guia de Execução, Configuração e Operação

**Projeto:** Horta Fácil — Gestão UEP Vegetais  
**Issue:** [#49](https://github.com/ifpebj-ti/gestao-uep-vegetais/issues/49)  
**Escopo:** execução local, configuração dos serviços Docker e operação básica do ambiente

## 1. Objetivo

Este guia orienta a preparação, execução, verificação e parada do ambiente do Horta Fácil. As instruções refletem os arquivos atualmente versionados no repositório, principalmente `docker-compose.yml`, `.env.example`, `backend/Dockerfile`, `frontend/Dockerfile` e `frontend/nginx.conf`.

> **Estado atual:** o repositório possui a estrutura de infraestrutura e os Dockerfiles, mas ainda não contém os manifests e o código final da aplicação (`package.json`, `src` e build do frontend). Portanto, o ambiente só ficará completamente executável depois que esses artefatos forem adicionados aos diretórios correspondentes.

## 2. Arquitetura do ambiente

O ambiente local é composto por três serviços:

| Serviço | Função | Porta padrão | Verificação |
| --- | --- | --- | --- |
| `backend` | API da aplicação | `8080` | `GET /health` |
| `frontend` | Aplicação web servida pelo Nginx | `80` | `GET /` |
| `database` | PostgreSQL 16 Alpine | `5432` | `pg_isready` |

Os serviços compartilham a rede Docker `gestao-uep-network`. O banco utiliza o volume nomeado `gestao-uep-pgdata`, preservando os dados quando os containers são recriados.

## 3. Pré-requisitos

- Docker Engine ou Docker Desktop instalado e em execução;
- Docker Compose v2, disponível pelo comando `docker compose`;
- Git para obter o código;
- acesso à porta `80`, `8080` e, somente quando necessário, `5432`;
- arquivos de dependência e código da aplicação presentes no backend e frontend.

Validar a instalação:

```bash
docker --version
docker compose version
git --version
```

## 4. Obtenção do projeto

```bash
git clone https://github.com/ifpebj-ti/gestao-uep-vegetais.git
cd gestao-uep-vegetais
```

Para reproduzir uma versão específica, preferir uma tag ou commit conhecido em vez de executar diretamente uma branch em desenvolvimento.

## 5. Configuração das variáveis de ambiente

Criar o arquivo local a partir do modelo:

```bash
cp .env.example .env
```

No Windows PowerShell:

```powershell
Copy-Item .env.example .env
```

Configurar, no mínimo, as seguintes variáveis:

| Variável | Finalidade | Exemplo de desenvolvimento |
| --- | --- | --- |
| `DB_HOST` | Host do PostgreSQL dentro da rede Docker | `database` |
| `DB_PORT` | Porta interna do PostgreSQL | `5432` |
| `DB_NAME` | Nome do banco | `gestao_uep` |
| `DB_USER` | Usuário do banco | valor definido pela equipe |
| `DB_PASS` | Senha do banco | senha forte local |
| `API_PORT` | Porta publicada da API | `8080` |
| `JWT_SECRET` | Chave usada pela autenticação | segredo aleatório local |
| `API_BASE_URL` | URL base da API | `http://localhost:8080` |
| `FRONTEND_PORT` | Porta publicada do frontend | `80` |
| `VITE_API_URL` | URL da API usada pelo frontend | `http://localhost:8080` |
| `TZ` | Fuso horário | `America/Sao_Paulo` |
| `LOG_LEVEL` | Nível de log | `info` |

Nunca versionar o arquivo `.env`. Os valores padrão presentes no Compose são convenientes apenas para desenvolvimento controlado e não devem ser utilizados em produção.

## 6. Inicialização

Na raiz do projeto, executar:

```bash
docker compose up -d --build
```

O comando constrói as imagens, inicia os serviços em segundo plano e mantém o banco persistido no volume nomeado.

Verificar os containers:

```bash
docker compose ps
```

Aguardar os serviços ficarem `healthy` antes de utilizar a aplicação. O backend depende do healthcheck do banco e possui seu próprio healthcheck em `/health`.

## 7. Acesso e validação

Com os serviços em execução:

```text
Frontend: http://localhost
API:      http://localhost:8080
Banco:    localhost:5432 — uso administrativo ou desenvolvimento
```

Validar pelo terminal:

```bash
curl http://localhost/
curl http://localhost:8080/health
```

No Windows PowerShell:

```powershell
Invoke-WebRequest http://localhost/
Invoke-WebRequest http://localhost:8080/health
```

Se a aplicação utilizar uma porta diferente, consultar `FRONTEND_PORT` e `API_PORT` no `.env`.

## 8. Operação diária

### Acompanhar logs

```bash
docker compose logs -f
docker compose logs -f backend
docker compose logs -f frontend
docker compose logs -f database
```

Não registrar senhas, tokens, chaves ou dados pessoais nos logs.

### Reiniciar serviços

```bash
docker compose restart
docker compose restart backend
```

### Parar o ambiente

```bash
docker compose stop
```

Esse comando interrompe os containers sem remover volumes.

### Encerrar e remover containers

```bash
docker compose down
```

Por padrão, o volume do PostgreSQL permanece. Para iniciar novamente, usar `docker compose up -d`.

> Não usar `docker compose down -v` sem confirmar a necessidade: a opção remove os volumes e pode apagar os dados locais do banco.

## 9. Build e atualização

Depois de alterar código, dependências, Dockerfiles ou configurações:

```bash
docker compose build --no-cache
docker compose up -d
```

Para conferir o arquivo final de configuração e as variáveis resolvidas:

```bash
docker compose config
```

Não compartilhar a saída desse comando quando ela contiver segredos reais.

Os Dockerfiles utilizam build multi-stage. O backend instala dependências de produção na imagem final e executa como usuário não-root. O frontend é compilado em uma etapa Node.js e servido pelo Nginx.

## 10. Banco de dados e persistência

O PostgreSQL armazena os dados em `gestao-uep-pgdata`. Para identificar o volume:

```bash
docker volume ls
docker volume inspect gestao-uep-pgdata
```

Para acessar o banco dentro do container:

```bash
docker compose exec database psql -U "$DB_USER" -d "$DB_NAME"
```

No PowerShell, os valores podem ser informados explicitamente conforme o `.env`:

```powershell
docker compose exec database psql -U postgres -d gestao_uep
```

Antes de atualizações importantes, realizar backup conforme o procedimento definido pela equipe. O volume Docker não substitui backup externo nem teste de restauração.

## 11. Configuração do Nginx

O frontend usa `frontend/nginx.conf` para:

- servir os arquivos estáticos;
- encaminhar rotas da SPA para `index.html`;
- aplicar cache aos assets estáticos;
- impedir acesso a arquivos ocultos.

O proxy `/api/` está preparado no arquivo, mas comentado. Se for habilitado, revisar a URL do backend, os headers encaminhados e as regras de CORS antes de disponibilizar o ambiente.

## 12. Troubleshooting

### O backend não inicia

```bash
docker compose logs backend
docker compose ps
```

Verificar se os arquivos de dependência existem em `backend/`, se o comando `node src/index.js` corresponde ao código implementado e se a porta `8080` não está ocupada.

### O frontend falha no build

Verificar se existe `package.json` em `frontend/`, se o script `build` está definido e se o build gera `frontend/dist`, que é o diretório copiado pelo Dockerfile atual.

### O banco não fica saudável

```bash
docker compose logs database
docker compose exec database pg_isready -U postgres -d gestao_uep
```

Verificar `DB_NAME`, `DB_USER`, `DB_PASS`, o volume persistente e possíveis conflitos na porta publicada.

### A porta já está em uso

Alterar `API_PORT`, `FRONTEND_PORT` ou `DB_EXTERNAL_PORT` no `.env` e recriar os serviços:

```bash
docker compose up -d --force-recreate
```

### A página abre, mas a API não responde

Verificar `VITE_API_URL`, o healthcheck do backend, as regras de CORS e se a aplicação frontend está utilizando a URL esperada no build.

## 13. Operação segura

- Não usar credenciais padrão fora do ambiente local.
- Não expor a porta do banco publicamente em homologação ou produção sem necessidade.
- Usar HTTPS nos ambientes acessíveis pela rede.
- Manter `.env` fora do Git e fornecer segredos por mecanismo apropriado.
- Atualizar imagens e dependências antes de publicar uma versão.
- Executar os healthchecks e revisar os logs após cada implantação.
- Fazer backup antes de migrações ou alterações destrutivas no banco.
- Restringir acesso ao Docker socket, ao volume do banco e às credenciais do ambiente.

## 14. Desligamento e limpeza

Para uma parada normal:

```bash
docker compose stop
```

Para remover containers e rede mantendo os dados:

```bash
docker compose down
```

Para remover também o volume, somente em ambiente descartável e após confirmação:

```bash
docker compose down -v
```

## 15. Checklist de execução e operação

- [ ] Docker e Docker Compose estão instalados e em execução.
- [ ] O repositório foi obtido na versão correta.
- [ ] O `.env` foi criado a partir do `.env.example`.
- [ ] Os segredos locais foram substituídos e não serão commitados.
- [ ] `docker compose config` foi revisado.
- [ ] Os serviços foram iniciados com `docker compose up -d --build`.
- [ ] Todos os healthchecks estão saudáveis.
- [ ] Frontend e endpoint `/health` foram validados.
- [ ] Logs foram revisados sem exposição de dados sensíveis.
- [ ] Backup foi realizado antes de alterações relevantes no banco.
- [ ] O ambiente foi desligado ou mantido conforme a necessidade operacional.

## 16. Referências

- [README.md](https://github.com/ifpebj-ti/gestao-uep-vegetais/blob/main/README.md)
- [.env.example](https://github.com/ifpebj-ti/gestao-uep-vegetais/blob/main/.env.example)
- [Docker Compose](https://github.com/ifpebj-ti/gestao-uep-vegetais/blob/main/docker-compose.yml)
- [Dockerfile do backend](https://github.com/ifpebj-ti/gestao-uep-vegetais/blob/main/backend/Dockerfile)
- [Dockerfile do frontend](https://github.com/ifpebj-ti/gestao-uep-vegetais/blob/main/frontend/Dockerfile)
- [Configuração do Nginx](https://github.com/ifpebj-ti/gestao-uep-vegetais/blob/main/frontend/nginx.conf)
- [Issue #49](https://github.com/ifpebj-ti/gestao-uep-vegetais/issues/49)

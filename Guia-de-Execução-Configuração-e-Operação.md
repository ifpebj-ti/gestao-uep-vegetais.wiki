# Guia de Execução, Configuração e Operação

> **Status:** válido para o ambiente local em evolução  
> **Escopo:** Docker Compose, backend Spring Boot, frontend Nginx e PostgreSQL  
> **Última revisão:** 29/09/2026

Este guia descreve como preparar e executar o ambiente local conforme os arquivos atuais do repositório.

## 1. Pré-requisitos

- Docker Engine ou Docker Desktop;
- Docker Compose v2 (docker compose);
- Git;
- portas disponíveis para frontend, API e PostgreSQL.

Validar:

~~~
docker --version
docker compose version
git --version
~~~

## 2. Configuração do ambiente

Na raiz do projeto, criar o arquivo local de variáveis:

~~~
Copy-Item .env.example .env
~~~

Configurar pelo menos:

| Variável | Finalidade |
| :--- | :--- |
| DB_HOST | Host do PostgreSQL; no Compose, normalmente database |
| DB_PORT | Porta interna do PostgreSQL |
| DB_NAME | Nome do banco |
| DB_USER | Usuário do banco |
| DB_PASS | Senha do banco |
| API_PORT | Porta publicada da API |
| JWT_SECRET | Chave aleatória da assinatura JWT |
| FRONTEND_PORT | Porta publicada do frontend |
| VITE_API_URL | URL da API utilizada pelo frontend |
| TZ | Fuso horário do ambiente |

Nunca versionar o .env. Os valores padrão do Compose são adequados apenas para desenvolvimento local controlado.

## 3. Inicialização

Na raiz do projeto:

~~~
docker compose up -d --build
docker compose ps
~~~

Aguardar o banco e o backend aparecerem como saudáveis.

## 4. Acesso e verificações

| Serviço | Endereço padrão | Verificação |
| :--- | :--- | :--- |
| Frontend | http://localhost | GET / |
| API | http://localhost:8080 | GET /actuator/health |
| PostgreSQL | localhost:5432 | pg_isready dentro do container |

No PowerShell:

~~~
Invoke-WebRequest http://localhost/
Invoke-WebRequest http://localhost:8080/actuator/health
~~~

O endpoint público de saúde é /actuator/health. Não usar /health na documentação ou nos procedimentos enquanto o backend mantiver a configuração atual.

## 5. Operação diária

Ver logs:

~~~
docker compose logs -f
docker compose logs -f backend
docker compose logs -f frontend
docker compose logs -f database
~~~

Reiniciar:

~~~
docker compose restart
docker compose restart backend
~~~

Parar sem remover volumes:

~~~
docker compose stop
~~~

Remover containers e rede, preservando o volume nomeado:

~~~
docker compose down
~~~

Evitar docker compose down -v, pois ele pode remover os dados locais do PostgreSQL.

## 6. Banco e persistência

O banco utiliza o volume nomeado gestao-uep-pgdata. O volume não substitui backup externo nem teste de restauração.

Para acessar o banco em desenvolvimento:

~~~
docker compose exec database psql -U postgres -d gestao_uep
~~~

Antes de alterações destrutivas, migrações ou atualizações importantes, definir e executar um procedimento de backup validado pela equipe.

## 7. Troubleshooting

### Backend não inicia

~~~
docker compose ps
docker compose logs backend
~~~

Verificar DB_HOST, DB_PORT, DB_NAME, DB_USER, DB_PASS, JWT_SECRET e a disponibilidade do PostgreSQL.

### Frontend falha no build

Verificar frontend/package.json, o script build e se o resultado é criado em frontend/dist, diretório utilizado pelo Dockerfile atual.

### Banco não fica saudável

~~~
docker compose logs database
docker compose exec database pg_isready -U postgres -d gestao_uep
~~~

Verificar credenciais, volume persistente e conflitos na porta 5432.

### Porta ocupada

Alterar API_PORT, FRONTEND_PORT ou DB_EXTERNAL_PORT no .env e recriar os serviços:

~~~
docker compose up -d --force-recreate
~~~

## 8. Operação segura

- não usar credenciais padrão fora do ambiente local;
- não expor a porta do banco em ambientes compartilhados sem necessidade;
- manter .env fora do Git;
- usar HTTPS em ambientes acessíveis pela rede;
- revisar logs sem expor senhas, tokens ou dados pessoais;
- fazer backup antes de mudanças destrutivas;
- revisar docker compose config sem compartilhar valores secretos.


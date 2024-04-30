## Requisitos gerais
- Sistema operacional Ubuntu 22 
- Docker 25

## Backend

### Requisitos

- Python 3.9
- Um banco de dados PostgreSQL configurado com a extensão PostGIS

### Passo a passo

1. Configure um banco de dados externo do PostgreSQL e execute o comando abaixo para ativar a extensão do PostGIS:

```SQL
CREATE EXTENSION postgis;
```

Ou, caso sua máquina possua o Docker instalado, execute o comando abaixo dentro da pasta backend para subir um banco já com o PostGIS configurado:

```bash
$ docker-compose up -d
```

2. Crie um arquivo .env na raiz da pasta do backend e preencha as seguintes variáveis de ambiente:

```
DOMAIN_BACKEND= FQDN do backend (localhost caso seja executado localmente)
DOMAIN_FRONTEND= FQDN do frontend (localhost caso seja executado localmente)

DJANGO_DEBUG= debug ativo ou não (TRUE ou FALSE)
DJANGO_SUPERUSER_EMAIL= login do super usuario do Django
DJANGO_SUPERUSER_PASSWORD= senha do supeu usuario do Django
DJANGO_SECRET_KEY= gere em https://djecrety.ir/

PGDATABASE= nome da base de dados
PGUSER= usuário do banco de dados
PGPASSWORD= senha do banco de dados
PGHOST= host do banco de dados
PGPORT= porta do banco de dados
```

Caso o banco esteja sendo executado dentro do container do Docker construído pelo docker-compose.yml desse projeto, coloque as seguintes credenciais do banco:

```
PGDATABASE=postgres
PGUSER=postgres
PGPASSWORD=postgres
PGHOST=localhost
PGPORT=5439
```

3. Instale o pipenv e as dependências do projeto:

```bash
$ apt install pipenv
$ pipenv install
$ pipenv shell
```

4. Execute o comando abaixo para preencher a base de dados com as tabelas necessárias:

```bash
$ python manage.py migrate
```

5. Execute o comando referente ao ambiente que deseja criar:

```bash
$ python manage.py runserver (ambiente de desenvolvimento)
$ gunicorn core.wsgi (ambiente de produção LINUX)
```

## Frontend

### Requisitos

- Node v18

### Passo a passo

1. Instale o pnpm e baixe as dependências necessárias comando abaixo na raiz da pasta do frontend:

```bash
$ npm install -g pnpm
$ pnpm install
```

2. Crie uma conta no Mapbox (https://account.mapbox.com/) e gere um TOKEN

3. Crie um arquivo .env na raiz da pasta do frontend e preencha as seguintes variáveis de ambiente:

```
MAPBOX_TOKEN= TOKEN gerado na plataforma do Mapbox
BASE_URL= FQDN do frontend
```

5. Execute o comando referente ao ambiente que deseja criar:

```bash
$ pnpm dev (Ambiente de desenvolvimento)
$ pnpm build (Ambiente de produção)
```

Obs.: No ambiente do produção será gerado uma pasta chamada .output. Essa pasta deve ser servida por um servidor HTTP da sua escolha (APACHE, NGINX e afins)



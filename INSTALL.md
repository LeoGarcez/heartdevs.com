# Guia de Instalação — He4rt Developers Platform

> Guia passo a passo para iniciantes rodarem o projeto na máquina local. Se você nunca configurou um ambiente Laravel + Docker antes, este é o lugar certo para começar.

Se travar em algum passo, dá uma olhada no fim do guia em **[Solução de problemas](#solução-de-problemas)** ou pergunta no Discord da [He4rt](https://discord.gg/he4rt).

---

## Sumário

- [O que você vai instalar](#o-que-você-vai-instalar)
- [Instalação por sistema operacional](#instalação-por-sistema-operacional)
    - [Windows (com WSL2)](#windows-com-wsl2)
    - [Alternativa: PHP nativo no Windows (sem WSL)](#alternativa-php-nativo-no-windows-sem-wsl)
    - [Linux (Ubuntu/Debian)](#linux-ubuntudebian)
    - [macOS](#macos)
- [Clonando e configurando o projeto](#clonando-e-configurando-o-projeto)
- [Subindo a infraestrutura (Docker)](#subindo-a-infraestrutura-docker)
- [Rodando o servidor de desenvolvimento](#rodando-o-servidor-de-desenvolvimento)
- [Rodando o bot do Discord](#rodando-o-bot-do-discord)
- [Solução de problemas](#solução-de-problemas)
- [Material de apoio (4noobs)](#material-de-apoio-4noobs)

---

## O que você vai instalar

Antes de mais nada, entenda que o projeto é um **monorepo Laravel modular** que inclui:

- Uma aplicação web (Laravel + Filament + Livewire)
- Um bot do Discord (rodando como serviço Laravel via Laracord)

Para rodar tudo, você precisa dos seguintes componentes na sua máquina:

| Ferramenta   | Versão         | Para que serve                                                                                                |
| ------------ | -------------- | ------------------------------------------------------------------------------------------------------------- |
| **PHP**      | 8.4+           | Linguagem em que o projeto roda                                                                               |
| **Composer** | 2.x            | Gerenciador de pacotes do PHP (instala dependências)                                                          |
| **Node.js**  | 24+            | Roda o frontend (Vite + Tailwind)                                                                             |
| **NPM**      | (vem com Node) | Gerenciador de pacotes do Node                                                                                |
| **Docker**   | 24+            | Sobe o PostgreSQL, Redis e Mailpit em containers (você não precisa instalar esses serviços direto na máquina) |
| **Git**      | qualquer       | Para clonar o repositório                                                                                     |

> **Por que Docker?** O projeto usa PostgreSQL 18, Redis 8 e Mailpit. Em vez de instalar cada um na sua máquina, o Docker sobe tudo isolado em containers prontos. É o jeito mais simples e o recomendado pelo time.

---

## Instalação por sistema operacional

### Windows (com WSL2)

> **Por que WSL2?** O ecossistema PHP/Laravel funciona muito melhor em ambiente Linux. Rodar diretamente no Windows costuma dar problema com permissões, paths e dependências nativas. **Recomendamos fortemente usar WSL2**, mesmo que dê um pouco mais de trabalho no início.

#### 1. Instalar o WSL2

Abra o **PowerShell como administrador** e rode:

```powershell
wsl --install -d Ubuntu
```

Reinicie o computador quando pedir. No primeiro boot do Ubuntu, defina seu usuário e senha.

> 📚 Se for sua primeira vez com WSL, dá uma olhada no [wsl4noobs](https://github.com/Salandin/wsl4noobs) — guia oficial da He4rt explicando o WSL do zero.

#### 2. Atualizar pacotes do Ubuntu

Dentro do terminal do **Ubuntu (WSL)**:

```bash
sudo apt update && sudo apt upgrade -y
```

#### 3. Instalar PHP 8.4 e extensões necessárias

O Ubuntu por padrão não tem PHP 8.4. Adicione o repositório do Ondrej:

```bash
sudo apt install -y software-properties-common
sudo add-apt-repository ppa:ondrej/php -y
sudo apt update
```

Instale o PHP 8.4 com **todas as extensões que o projeto precisa**:

```bash
sudo apt install -y \
  php8.4 php8.4-cli php8.4-common \
  php8.4-bcmath php8.4-curl php8.4-mbstring \
  php8.4-xml php8.4-zip php8.4-intl \
  php8.4-pgsql php8.4-sqlite3 \
  php8.4-redis php8.4-gd \
  php8.4-fileinfo php8.4-tokenizer
```

> **Por que essas extensões?**
>
> - `pgsql` → conexão com o PostgreSQL
> - `sqlite3` → banco padrão do `.env.example` (testes rápidos)
> - `redis` → cache e filas
> - `mbstring`, `xml`, `curl`, `bcmath`, `intl` → exigidas pelo Laravel
> - `gd`, `fileinfo` → uploads de imagem (medialibrary)
> - `zip` → exigida pelo Composer

Confirme que deu certo:

```bash
php -v        # deve mostrar PHP 8.4.x
php -m | sort # lista todas as extensões habilitadas
```

#### 4. Instalar o Composer

```bash
curl -sS https://getcomposer.org/installer | php
sudo mv composer.phar /usr/local/bin/composer
sudo chmod +x /usr/local/bin/composer
composer --version
```

> 📚 Se quer entender PHP a fundo antes de continuar: [php4noobs](https://github.com/danielhe4rt/php4noobs).

#### 5. Instalar o Node.js 24

Use o `nvm` (gerenciador de versões do Node):

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.1/install.sh | bash
# fecha e reabre o terminal
nvm install 24
nvm use 24
node -v   # deve mostrar v24.x.x
npm -v
```

#### 6. Instalar o Docker Desktop

No **Windows** (não no WSL), baixe e instale o **[Docker Desktop](https://www.docker.com/products/docker-desktop/)**. Durante a instalação:

- Marque a opção **"Use WSL 2 instead of Hyper-V"**
- Em **Settings → Resources → WSL Integration**, ative a integração com sua distro Ubuntu

Confirme dentro do **WSL** (Ubuntu):

```bash
docker --version
docker compose version
```

> ⚠️ **Importante**: o projeto **deve ser clonado dentro do filesystem do WSL** (ex: `~/projetos/`), nunca em `/mnt/c/...`. Se clonar em `/mnt/c/`, performance fica horrível e algumas coisas quebram (permissões, file watchers do Vite, etc).

---

### Alternativa: PHP nativo no Windows (sem WSL)

> ⚠️ **Não é o caminho recomendado.** Você vai bater em problemas de paths, permissões e extensões nativas que no WSL simplesmente não acontecem. Use só se tiver um motivo forte pra não usar WSL.

Diferente do Linux/macOS — onde `apt`/`brew` instala o PHP **com extensões já habilitadas** — no Windows o PHP vem com **todas as extensões comentadas no `php.ini`**. Você precisa habilitar manualmente as que o projeto usa.

#### 1. Baixar o PHP

1. Acesse [windows.php.net/download](https://windows.php.net/download/)
2. Baixe a versão **PHP 8.4 — Thread Safe x64 (VS17)** em formato `.zip`
3. Extraia pra uma pasta sem espaços (ex: `C:\php\`)

#### 2. Adicionar o PHP ao PATH

1. **Win + R** → digite `sysdm.cpl` → Enter
2. Aba **Avançado** → **Variáveis de ambiente**
3. Em **Variáveis do sistema**, edite a variável `Path`
4. Adicione `C:\php` (ou o caminho onde extraiu)
5. Confirme. Abra um **novo** PowerShell e teste:

```powershell
php -v
```

#### 3. Criar o `php.ini`

Na pasta do PHP (ex: `C:\php\`) você vai ver dois arquivos:

- `php.ini-development` ← config recomendada pra dev
- `php.ini-production` ← config pra produção

**Faça uma cópia** chamada `php.ini`:

```powershell
Copy-Item C:\php\php.ini-development C:\php\php.ini
```

#### 4. Habilitar as extensões necessárias

Abra `C:\php\php.ini` em qualquer editor (VS Code, Notepad, etc).

Ache a seção `Dynamic Extensions` (perto da linha 920–960). Cada extensão aparece comentada assim:

```ini
;extension=bcmath
;extension=curl
;extension=fileinfo
;extension=gd
;extension=intl
;extension=mbstring
;extension=openssl
;extension=pdo_pgsql
;extension=pdo_sqlite
;extension=sqlite3
;extension=sodium
;extension=zip
```

**Remova o `;` do início de cada linha** das extensões que o projeto precisa:

```ini
extension=bcmath
extension=curl
extension=fileinfo
extension=gd
extension=intl
extension=mbstring
extension=openssl
extension=pdo_pgsql
extension=pdo_sqlite
extension=sqlite3
extension=sodium
extension=zip
```

> 💡 **O `;` é o caractere de comentário do `.ini`.** Tirando ele, a linha passa a valer.

Você também pode precisar definir o `extension_dir`. Procure por essa linha:

```ini
;extension_dir = "ext"
```

Descomente (tire o `;`):

```ini
extension_dir = "ext"
```

#### 5. Verificar

Salve o `php.ini`, abra um **novo** PowerShell e rode:

```powershell
php -m
```

Esse comando lista todas as extensões carregadas. Você deve ver `pdo_pgsql`, `sqlite3`, `mbstring`, `gd`, etc na lista. Se alguma não apareceu, você esqueceu de descomentar — volta no `php.ini`.

#### 6. Instalar o Composer

Baixe o instalador oficial: [getcomposer.org/Composer-Setup.exe](https://getcomposer.org/Composer-Setup.exe)

Durante a instalação, ele vai pedir o caminho do PHP — aponta pra `C:\php\php.exe`.

Teste:

```powershell
composer --version
```

#### 7. Node.js + Docker Desktop

- **Node 24**: baixe o instalador em [nodejs.org](https://nodejs.org/) (versão LTS) ou use [nvm-windows](https://github.com/coreybutler/nvm-windows)
- **Docker Desktop**: igual ao caminho do WSL — baixe em [docker.com/products/docker-desktop](https://www.docker.com/products/docker-desktop/)

> ⚠️ **Limitação real**: mesmo com tudo isso configurado, esbarrar em `realpath`, separadores de path (`\` vs `/`), permissões NTFS e differential file watching do Vite é **muito comum**. Se possível, volte pra opção WSL — é mais simples no longo prazo.

---

### Linux (Ubuntu/Debian)

#### 1. Instalar PHP 8.4 e extensões

```bash
sudo apt install -y software-properties-common
sudo add-apt-repository ppa:ondrej/php -y
sudo apt update

sudo apt install -y \
  php8.4 php8.4-cli php8.4-common \
  php8.4-bcmath php8.4-curl php8.4-mbstring \
  php8.4-xml php8.4-zip php8.4-intl \
  php8.4-pgsql php8.4-sqlite3 \
  php8.4-redis php8.4-gd \
  php8.4-fileinfo php8.4-tokenizer
```

Confirme:

```bash
php -v
```

#### 2. Instalar o Composer

```bash
curl -sS https://getcomposer.org/installer | php
sudo mv composer.phar /usr/local/bin/composer
sudo chmod +x /usr/local/bin/composer
```

#### 3. Instalar Node.js 24 (via nvm)

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.1/install.sh | bash
# fecha e reabre o terminal
nvm install 24
nvm use 24
```

#### 4. Instalar Docker e Docker Compose

```bash
sudo apt install -y docker.io docker-compose-plugin
sudo usermod -aG docker $USER
# faça logout e login para o grupo docker valer
```

Confirme:

```bash
docker run --rm hello-world
```

---

### macOS

#### 1. Instalar Homebrew (se ainda não tiver)

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

#### 2. Instalar PHP 8.4

```bash
brew install php@8.4
brew link --force --overwrite php@8.4
php -v
```

A maioria das extensões necessárias já vêm habilitadas por padrão no PHP do Homebrew. Se precisar de algo extra (raro):

```bash
pecl install redis
```

#### 3. Instalar Composer

```bash
brew install composer
```

#### 4. Instalar Node.js 24

```bash
brew install nvm
nvm install 24
nvm use 24
```

#### 5. Instalar Docker Desktop

Baixe e instale o **[Docker Desktop para Mac](https://www.docker.com/products/docker-desktop/)**.

Confirme:

```bash
docker --version
docker compose version
```

---

## Clonando e configurando o projeto

> Daqui pra frente os passos são iguais em todos os SOs. **Se você está no Windows com WSL, rode tudo dentro do terminal Ubuntu.**

#### 1. Clonar o repositório

```bash
git clone https://github.com/he4rt/heartdevs.com.git
cd heartdevs.com
```

#### 2. Rodar o setup inicial

Esse comando instala dependências PHP, Node, gera a key de aplicação e cria o link de storage:

```bash
make setup
```

> Se `make` não estiver instalado: `sudo apt install make` (Linux/WSL) ou `brew install make` (macOS). Como alternativa, dá pra rodar `composer run-script setup` direto.

#### 3. Conferir o `.env`

O `make setup` cria o arquivo `.env` a partir de `.env.example`. Por padrão ele já vem configurado pra usar **SQLite** (banco em arquivo, mais simples pra começar).

Se quiser usar o **PostgreSQL via Docker** (recomendado, mais próximo de produção), edite o `.env`:

```env
DB_CONNECTION=pgsql
DB_HOST=127.0.0.1
DB_PORT=5432
DB_DATABASE=dev_he4rtbot
DB_USERNAME=postgres
DB_PASSWORD=postgres
```

---

## Subindo a infraestrutura (Docker)

Os serviços externos (banco, cache, e-mail de teste) sobem em containers. **Você não precisa instalar PostgreSQL ou Redis na sua máquina**.

#### O que vai subir

O `docker-compose.yml` define três serviços:

| Container          | Porta                      | O que é                                                                                                            |
| ------------------ | -------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| `he4rtbot-db`      | 5432                       | PostgreSQL 18 (banco de dados principal)                                                                           |
| `he4rtbot-redis`   | 6379                       | Redis 8 (cache, sessões, filas)                                                                                    |
| `he4rtbot-mailpit` | 1025 (SMTP), 8025 (Web UI) | Captura e-mails enviados pelo app sem mandar pra ninguém. Acesse em [http://localhost:8025](http://localhost:8025) |

#### Subir os containers

```bash
make env-up
```

Isso é equivalente a `docker compose up --detach`. A primeira execução vai baixar as imagens (alguns minutos). Depois sobe em segundos.

#### Verificar se subiu

```bash
docker ps
```

Você deve ver os três containers rodando com status **healthy**. Se algum estiver `unhealthy` ou parado, veja [Solução de problemas](#solução-de-problemas).

#### Rodar as migrations (criar as tabelas)

Com o banco subido, popule as tabelas:

```bash
php artisan migrate:fresh --seed
```

Atalho via Makefile:

```bash
make migrate-fresh
```

#### Derrubar a infra (quando quiser parar)

```bash
make env-down
```

> ⚠️ `make env-down` remove **volumes e imagens**. Os dados do banco vão embora. É intencional pro ambiente de dev — se quiser persistir, use `docker compose down` direto (sem `--volumes`).

---

## Rodando o servidor de desenvolvimento

Com a infra de pé e o `.env` configurado:

```bash
make dev
```

Esse comando sobe **quatro processos em paralelo** (usando `concurrently`):

- 🟦 `server` — `php artisan serve` (HTTP em [http://localhost:8000](http://localhost:8000))
- 🟪 `queue` — `php artisan queue:listen` (processa jobs da fila)
- 🟥 `logs` — `php artisan pail` (mostra logs em tempo real)
- 🟧 `vite` — `npm run dev` (servidor de assets do frontend)

Acesse [http://localhost:8000](http://localhost:8000) no navegador. O painel admin do Filament fica em [http://localhost:8000/admin](http://localhost:8000/admin) (crie um usuário admin via tinker se precisar).

Pra parar tudo: `Ctrl+C` no terminal onde rodou `make dev`.

---

## Rodando o bot do Discord

O bot é um processo separado. Rode em **outro terminal**, com a infra já no ar:

```bash
make bot
```

> ⚠️ Pra o bot funcionar você precisa preencher as variáveis `DISCORD_*` e `HE4RT_DISCORD_*` no `.env` com credenciais do Discord Developer Portal. Pra desenvolvimento sem o bot, ignore esse passo.

---

## Solução de problemas

### `make: command not found`

Instale o `make`:

- **Ubuntu/Debian/WSL**: `sudo apt install make`
- **macOS**: `brew install make`

### `php: command not found` (depois de instalar)

Provavelmente o terminal está usando uma versão antiga. Feche e abra de novo. Se persistir, confira o PATH:

```bash
which php
php -v
```

### `Class "Redis" not found` ou erros de extensão

Faltou alguma extensão. Confira o que está habilitado:

```bash
php -m | grep -i redis
php -m | grep -i pgsql
```

Se faltar, instale: `sudo apt install php8.4-<extensao>`.

### Docker: `Cannot connect to the Docker daemon`

- **WSL**: garanta que o Docker Desktop está aberto no Windows e que a integração WSL está ativada (Settings → Resources → WSL Integration).
- **Linux nativo**: `sudo systemctl start docker` e adicione seu usuário ao grupo `docker` (precisa logout/login).

### Container `he4rtbot-db` não fica `healthy`

Confira se a porta 5432 já não está em uso por outro PostgreSQL local:

```bash
sudo lsof -i :5432   # Linux/macOS
```

Se sim, pare o serviço local ou mude a porta no `docker-compose.yml`.

### `SQLSTATE[08006] could not connect to server`

O Laravel não está achando o Postgres. Confira:

1. Os containers estão rodando? (`docker ps`)
2. O `.env` aponta pra `DB_HOST=127.0.0.1` e `DB_PORT=5432`?
3. Você rodou `php artisan config:clear` depois de editar o `.env`?

### Vite não atualiza ao salvar arquivos (WSL)

Você clonou o projeto em `/mnt/c/...`? Mova pra dentro do WSL (ex: `~/projetos/heartdevs`). File watchers não funcionam bem cruzando filesystems.

### `Permission denied` em `storage/` ou `bootstrap/cache/`

```bash
sudo chmod -R 775 storage bootstrap/cache
sudo chown -R $USER:$USER storage bootstrap/cache
```

---

## Material de apoio (4noobs)

A He4rt mantém uma série de guias **4noobs** — material introdutório feito por gente da comunidade pra quem está começando. Se algum passo deste guia ficou confuso, esses recursos vão te ajudar a entender o "porquê" das ferramentas:

- 🐘 [php4noobs](https://github.com/danielhe4rt/php4noobs) — PHP do zero
- 🐧 [wsl4noobs](https://github.com/Salandin/wsl4noobs) — WSL e desenvolvimento no Windows
- 🐳 [docker4noobs](https://github.com/LeoGarcez/docker4noobs) — Docker do zero

---

## Próximos passos

Depois que o projeto estiver rodando:

- ✅ Leia o [README principal](./README.md) para entender a divisão de módulos
- ✅ Rode os testes: `make test`
- ✅ Confira a qualidade do código: `make check` (Pint + PHPStan + Rector em modo dry-run)
- ✅ Explore os módulos em `app-modules/`

Bom código! 💜

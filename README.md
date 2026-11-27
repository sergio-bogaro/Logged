# Logged

**Seu tracker pessoal de mídias, rodando no seu próprio servidor.**

O Logged reúne filmes, séries, animes, mangás, jogos, livros e músicas em um só lugar.
Registre o que você está consumindo, acompanhe o progresso, dê notas, escreva reviews e
veja estatísticas da sua biblioteca.

- **Biblioteca unificada** — sete tipos de mídia, com status, progresso, notas e reviews.
- **Favoritos, backlog e visualizações** — organize o que está assistindo, lendo ou jogando.
- **Estatísticas** — gráficos e números da sua biblioteca.
- **Importação e sincronização** — importe arquivos do Letterboxd, Goodreads, IMDb,
  Grouvee e Infinite Backlog; mantenha AniList, MyAnimeList, Trakt, Kitsu, Simkl,
  Hardcover, Open Library e Suwayomi sincronizados por integração.
- **Integrações opcionais** — TMDB para filmes, IGDB para jogos e Suwayomi para mangás.
- **Seus dados no seu servidor** — banco SQLite e imagens ficam em um volume Docker.
- **Temas e idiomas** — temas claro/escuro (incluindo variantes roxa e verde) e interface
  em português e inglês.

## Como funciona

O Logged é composto por dois projetos:

| Projeto | Descrição |
|---|---|
| [LoggedApp](https://github.com/sergio-bogaro/LoggedApp) | Frontend React + Vite, servido por Nginx |
| [LoggedApi](https://github.com/sergio-bogaro/LoggedApi) | Backend FastAPI + SQLite |

No deploy, o navegador conversa apenas com a porta **5173**. O Nginx entrega o frontend e faz
proxy das chamadas de API para o backend:

```text
navegador
   │  http://<servidor>:5173
   ▼
Nginx
   ├── / ........................ frontend (arquivos estáticos)
   └── /api, /auth, /uploads,
       /docs, /health ........... FastAPI :8000
                                        │
                                        ▼
                              SQLite + uploads + backups
                              (volume Docker)
```

Como tudo passa pela mesma origem, **não há CORS** e o app funciona de qualquer dispositivo
da rede. No deploy, apenas a porta do frontend (5173 por padrão) é exposta; a API fica na
rede interna do Docker.

## Início rápido com Docker

### Pré-requisitos

- Docker com Compose v2 (`docker compose version`) — Docker Desktop no Windows/macOS ou
  Docker Engine no Linux.
- Nenhuma outra dependência. Não é preciso instalar Python ou Node.

### 1. Clone o repositório

```bash
git clone https://github.com/sergio-bogaro/Logged.git
cd Logged
```

### 2. Suba as imagens publicadas

```bash
docker compose -f deploy/docker-compose.yml up -d
```

Esse comando baixa as imagens prontas do GHCR e não precisa compilar nada. Os submodules
podem estar vazios; eles só são necessários para o build local.

### 3. Acesse o Logged

Abra **http://localhost:5173** ou, de outro dispositivo da rede,
**http://IP-DO-SERVIDOR:5173**.

Na primeira vez:

1. Crie sua conta em **Registrar**.
2. Siga o onboarding para escolher idioma, tema, tipos de mídia, chaves de busca e conectar suas bibliotecas.
3. Opcionalmente, ajuste as chaves de TMDB/IGDB em **Configurações → Chaves**.
4. Comece adicionando títulos à biblioteca.

> As chaves de API são opcionais. Sem a chave de um tipo, a busca e o tracking
> correspondente ficam indisponíveis. Você pode configurá-las depois em
> **Configurações → Chaves**.

### Verificar se subiu

```bash
docker compose -f deploy/docker-compose.yml ps
curl http://localhost:5173/health
```

A resposta esperada é `{"status":"healthy"}`.

### Sem clonar o repositório

Se quiser apenas o arquivo de deploy:

```bash
mkdir logged && cd logged
curl -fsSLO https://raw.githubusercontent.com/sergio-bogaro/Logged/master/deploy/docker-compose.yml
docker compose up -d
```

## Rodar a partir do código

Use esta opção para desenvolvimento ou para modificar o projeto. As imagens serão
construídas a partir dos submodules.

```bash
git clone --recurse-submodules https://github.com/sergio-bogaro/Logged.git
cd Logged
docker compose up -d --build
```

Se você já clonou sem os submodules:

```bash
git submodule update --init --recursive
```

Nesse modo, o frontend fica em **http://localhost:5173** e a API também é exposta
diretamente em **http://localhost:8000** (Swagger em **http://localhost:8000/docs**).
Via Nginx, o Swagger também está em **http://localhost:5173/docs**.

> O compose de deploy e o compose da raiz são projetos Docker diferentes, com volumes
> separados. Use sempre o mesmo compose para os seus dados ou ajuste o volume no compose
> escolhido.

Para acompanhar a inicialização:

```bash
docker compose logs -f
```

O container da API executa, nesta ordem: **backup → migrações Alembic → servidor**. Se o
backup falhar, a API não sobe e a mensagem aparece nos logs.

## Configuração

Nenhuma variável é obrigatória para começar. As principais opções são:

| Variável | Padrão | Descrição |
|---|---|---|
| `LOGGED_TAG` | `latest` | Tag das imagens (ex.: `1.0.0`). Use apenas no compose de deploy |
| `LOGGED_WEB_PORT` | `5173` | Porta do frontend no host (compose de deploy) |
| `TMDB_API_KEY` | — | Fallback de instância para filmes (opcional) |
| `IGDB_CLIENT_ID` | — | Fallback de instância para jogos (opcional) |
| `IGDB_CLIENT_SECRET` | — | Fallback de instância para jogos (opcional) |

No **deploy**, defina essas variáveis em um arquivo `.env` ao lado do
`deploy/docker-compose.yml`:

```bash
cp .env.example deploy/.env
# edite deploy/.env se quiser
```

No **build local**, o compose da raiz lê:

- `.env` na raiz para `TMDB_API_KEY`;
- `LoggedApi/.env` (opcional) para IGDB, sincronizadores e demais variáveis do backend.

Veja todas as variáveis do backend no
[README da API](https://github.com/sergio-bogaro/LoggedApi/blob/master/README.md#configuração).

### Chaves de API

As chaves **nunca são embutidas na imagem nem enviadas ao navegador**: o backend faz as
chamadas ao TMDB e ao IGDB usando a chave resolvida no servidor.

Ordem de resolução:

1. **Chave do usuário** — cadastrada no app em **Integrações**. Fica salva no banco.
2. **Fallback da instância** — variáveis de ambiente do compose.

A interface mostra apenas o status da chave (pessoal, fornecida pelo servidor ou não
configurada). Para remover uma chave pessoal, use **Limpar**.

> As chaves ficam salvas em texto plano no SQLite, coerente com a autenticação simples do
> projeto. Proteja o acesso ao servidor e aos backups.

| Integração | Chaves | Como obter |
|---|---|---|
| TMDB (filmes) | `TMDB_API_KEY` | [themoviedb.org/settings/api](https://www.themoviedb.org/settings/api) — crie a conta e solicite uma API Key de uso pessoal |
| IGDB (jogos) | `IGDB_CLIENT_ID` + `IGDB_CLIENT_SECRET` | [dev.twitch.tv/console/apps](https://dev.twitch.tv/console/apps) — registre um app com uma conta Twitch |
| Suwayomi (mangás) | Configurada por usuário no app | Informe a URL do seu Suwayomi-Server em **Integrações** |

## Dados, backup e atualização

### Onde ficam os dados

O compose usa o volume Docker `logged_data`, montado em `/data`:

```text
/data/logged.db      banco SQLite
/data/uploads/       imagens enviadas
/data/backups/       backups automáticos
```

O backup roda no **startup do container** e aplica retenção automática (diária, semanal e
mensal). Para gerar um backup manual, listar ou copiar os arquivos:

```bash
docker compose -f deploy/docker-compose.yml exec api python scripts/backup.py
docker compose -f deploy/docker-compose.yml exec api ls -lh /data/backups
mkdir -p backups
docker compose -f deploy/docker-compose.yml cp api:/data/backups/. backups/
```

Para ter os dados visíveis no host e facilitar o backup, troque o volume por um bind mount
no compose:

```yaml
    volumes:
      - /caminho/no/host/logged:/data
```

O passo a passo completo de restauração está no
[README da API](https://github.com/sergio-bogaro/LoggedApi/blob/master/README.md#backup-e-restauração).

> Nunca use `docker compose down -v` em produção: a flag `-v` apaga o volume e, com ele,
> o banco e as imagens.

### Atualizar

Com uma tag fixa (`LOGGED_TAG=1.0.0`) ou com `latest`:

```bash
docker compose -f deploy/docker-compose.yml pull
docker compose -f deploy/docker-compose.yml up -d
```

Em painéis como Portainer, Dockge ou Komodo, use **Pull & Redeploy** / **Recreate**. O banco
e os uploads são preservados; as migrações são aplicadas automaticamente no startup.

### Comandos do dia a dia

Nos comandos de deploy, use o prefixo `docker compose -f deploy/docker-compose.yml`. No
build local, basta `docker compose`.

| Ação | Comando |
|---|---|
| Ver status | `docker compose ps` |
| Ver logs | `docker compose logs -f` |
| Parar | `docker compose stop` |
| Iniciar | `docker compose start` |
| Reiniciar | `docker compose restart` |
| Remover os containers (mantém os dados) | `docker compose down` |
| Remover containers e dados | `docker compose down -v` — **evite**, apaga o volume |

## Outros ambientes

<details>
<summary>Portainer, Dockge, Komodo, CasaOS e dashboards</summary>

O arquivo [`deploy/docker-compose.yml`](deploy/docker-compose.yml) foi feito para funcionar
em qualquer gerenciador de containers.

- **Portainer:** Stacks → **Add stack** → cole o conteúdo do compose (ou aponte para o
  repositório Git com esse caminho) → **Deploy**.
- **Dockge:** novo stack → cole o YAML → **Deploy**.
- **Komodo:** **Create Stack** → use o compose como stack.
- **CasaOS:** App Store → **+** → **Install a customized app** → **Import** → cole o
  compose. O bloco `x-casaos` no fim do arquivo fornece os metadados do tile.
- **Homarr / Homepage / Dashy / Heimdall:** não consomem compose; apenas cadastre um link
  para `http://IP-DO-SERVIDOR:5173`.

Em todos os casos, as variáveis de fallback (`TMDB_API_KEY`, `IGDB_*`) podem ser definidas
no painel do stack. Cada usuário também pode cadastrar as próprias chaves dentro do app.

</details>

## Desenvolvimento

Cada subprojeto tem instruções próprias:

- [README do backend (LoggedApi)](https://github.com/sergio-bogaro/LoggedApi/blob/master/README.md) —
  rodar sem Docker, testes, migrações, backup e variáveis de ambiente.
- [README do frontend (LoggedApp)](https://github.com/sergio-bogaro/LoggedApp/blob/master/README.md) —
  rodar o Vite, scripts de qualidade, estrutura e convenções.

Testes do backend (com o virtualenv ativado):

```bash
cd LoggedApi
python -m unittest discover -s tests -v
```

Checagens do frontend:

```bash
cd LoggedApp
npm ci
npx tsc -b
npx eslint .
npm run build
```

## Solução de problemas

| Sintoma | Causa / solução |
|---|---|
| A API não responde de outro dispositivo | Acesse pela porta **5173** (mesma origem). A 8000 só existe no build local e não deve ser exposta |
| `manifest unknown` ou erro ao baixar a imagem | Pacote do GHCR privado ou tag inexistente. Torne o pacote público e confira `LOGGED_TAG` |
| Porta 5173 em uso | Ajuste `LOGGED_WEB_PORT` no `.env` do deploy |
| A imagem não atualiza | Rode `pull` e recrie o container (`up -d`). Em painéis, use Pull & Redeploy |
| Busca de filmes ou jogos indisponível | Configure a chave em **Integrações** ou defina `TMDB_API_KEY` / `IGDB_*` como fallback |
| Container da API reiniciando | Veja `docker compose -f deploy/docker-compose.yml logs api`. O startup para se o backup falhar |
| `permission denied` em bind mount | Garanta que o usuário do container possa escrever na pasta do host |
| Os dados sumiram | Verifique se o volume foi removido (`down -v`). Restaure o backup e evite apagar volumes |
| Swagger não abre | Use `http://localhost:5173/docs` no deploy ou `http://localhost:8000/docs` no build local |

## Estrutura do repositório

```text
.
├── docker-compose.yml          # desenvolvimento local (build dos submodules)
├── deploy/
│   └── docker-compose.yml      # deploy com imagens prontas + metadados CasaOS
├── .env.example                # chaves de fallback (opcionais)
├── LoggedApi/                  # submodule — backend FastAPI
└── LoggedApp/                  # submodule — frontend React + Nginx
```

Os dois subdiretórios são repositórios Git independentes na branch `master`.

## Publicar novas imagens (mantenedores)

Os workflows `.github/workflows/docker-publish.yml` de cada submodule publicam no GHCR:

- push em `master` → tags `latest` e `sha-<curto>`;
- tag `v1.2.3` → tags `1.2.3`, `1.2`, `1` e `latest`.

Imagens:

- `ghcr.io/sergio-bogaro/logged-api`
- `ghcr.io/sergio-bogaro/logged-web`

Após o primeiro push, marque os pacotes `logged-api` e `logged-web` como **públicos** em
Package → Settings → Change visibility.

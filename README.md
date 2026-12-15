# 🎮 Minha Gameteca

Painel web com os jogos que já joguei, para mostrar nas lives. É um único `index.html` (HTML, CSS e JavaScript puros), com dados no Supabase e hospedagem no GitHub Pages.

## Funcionalidades

- Cards responsivos com capa, status, plataforma e ano
- Busca por nome e filtro por status: Zerado, Jogando, Pausado e Platinado
- Detalhes com gênero, horas, nota, observação e playlist do YouTube
- Modo admin: adicionar, editar, excluir, exportar e importar
- Busca automática de capa, ano e gêneros pela RAWG
- Capa por URL ou upload (redimensionada para até 600 px)

## Estrutura

```
.
├── index.html
└── README.md
```

## Publicação

1. Envie os arquivos para a branch `main` de um repositório público.
2. Em **Settings → Pages**, escolha **Deploy from a branch**, `main`, `/ (root)`.
3. Acesse `https://SEU-USUARIO.github.io/NOME-DO-REPOSITORIO/`.

## Como usar

1. Clique em **Entrar** e use a conta de admin.
2. Clique em **+ Adicionar Jogo**.
3. Cole sua [chave da RAWG](https://rawg.io/apidocs) (fica salva só no navegador).
4. Digite o nome, clique em **Buscar dados e capa**, complete os campos e salve.

## Supabase

| Recurso | Nome |
|---|---|
| Tabela | `live_games_entries` |
| Bucket público | `game-covers` |
| Pasta das capas | `live_games_covers/` |

Colunas: `id`, `title`, `cover_url`, `status`, `platform`, `release_year`, `genres`, `hours`, `rating`, `notes`, `playlist_url`, `created_at`.

A leitura é pública e a escrita é restrita a administradores pela função `is_admin()`, já existente no projeto. A criação está registrada na migração `live_games_setup`.

`SUPABASE_URL` e `SUPABASE_ANON_KEY` ficam no topo do script em `index.html`. A chave usada é a publishable, que pode ser pública. **Nunca** coloque no arquivo a chave `secret` ou `service_role`.

## Backup

- **Exportar JSON** salva a lista de jogos.
- **Importar JSON** adiciona ou atualiza jogos, sem apagar os demais. Também aceita o backup da versão antiga (`localStorage`).
- O backup guarda os links das capas, não os arquivos. Excluir um jogo apaga a capa enviada por upload.

## Créditos

Dados e capas: [RAWG](https://rawg.io/).

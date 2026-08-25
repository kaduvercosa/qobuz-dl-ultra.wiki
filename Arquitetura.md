# Arquitetura

25 módulos, cerca de 12.600 linhas. Página voltada a quem vai mexer no código.

## Mapa dos módulos

### Entrada e interface

| Módulo | Linhas | Papel |
|---|---|---|
| `cli.py` | 1227 | ponto de entrada, roteamento, assistente de configuração |
| `commands.py` | 764 | definição de todo o argparse |
| `ui.py` | 556 | camada única de apresentação no terminal |
| `color.py` | 165 | paleta e cor de destaque |
| `stats_view.py` | 133 | renderização do comando `stats` |

### Núcleo de download

| Módulo | Linhas | Papel |
|---|---|---|
| `downloader.py` | 2520 | download, barras de progresso, fallback segmentado |
| `core.py` | 1873 | classe `QobuzDL`, orquestração, seleção interativa |
| `qopy.py` | 969 | cliente da API do Qobuz |
| `metadata.py` | 736 | escrita de tags FLAC/MP3, capas embutidas |
| `bundle.py` | 89 | extração de `app_id` e secrets |

### Funcionalidades

| Módulo | Linhas | Papel |
|---|---|---|
| `utils.py` | 633 | m3u, filtro de discografia, limpeza de nomes, caminhos |
| `retro_tagger.py` | 609 | injeção retroativa de letras |
| `lyrics_engine.py` | 471 | cascata de fontes de letras, `.lrc` bilíngue |
| `sync.py` | 354 | `--sync-db` e `--find-duplicates` |
| `db.py` | 348 | SQLite e migrações de esquema |
| `settings.py` | 329 | fusão de CLI + config.ini |
| `sync_playlist.py` | 306 | espelhamento de playlist |
| `playlist_import.py` | 273 | parser de exports de outras plataformas |
| `radar.py` | 206 | feed RSS de lançamentos |
| `watcher.py` | 141 | monitoramento de pasta |
| `musicbrainz.py` | 140 | MBID via ISRC |
| `constants.py`, `exceptions.py` | 13 / 22 | constantes e hierarquia de exceções |

---

## Como as opções são resolvidas

O ponto mais delicado da arquitetura. O `settings.py` funde três fontes:


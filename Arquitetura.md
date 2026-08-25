# Arquitetura

25 módulos, cerca de 12.600 linhas. Página voltada a quem vai mexer no código.

## Mapa dos módulos

### Entrada e interface

| Módulo | Linhas | Papel |
|—|—|—|
| `cli.py` | 1227 | ponto de entrada, roteamento, assistente de configuração |
| `commands.py` | 764 | definição de todo o argparse |
| `ui.py` | 556 | camada única de apresentação no terminal |
| `color.py` | 165 | paleta e cor de destaque |
| `stats_view.py` | 133 | renderização do comando `stats` |

### Núcleo de download

| Módulo | Linhas | Papel |
|—|—|—|
| `downloader.py` | 2520 | download, barras de progresso, fallback segmentado |
| `core.py` | 1873 | classe `QobuzDL`, orquestração, seleção interativa |
| `qopy.py` | 969 | cliente da API do Qobuz |
| `metadata.py` | 736 | escrita de tags FLAC/MP3, capas embutidas |
| `bundle.py` | 89 | extração de `app_id` e secrets |

### Funcionalidades

| Módulo | Linhas | Papel |
|—|—|—|
| `utils.py` | 633 | m3u, filtro de discografia, limpeza de nomes, caminhos |
| `retro_tagger.py` | 609 | injeção retroativa de letras |
| `lyrics_engine.py` | 471 | cascata de fontes de letras, `.lrc` bilíngue |
| `sync.py` | 354 | `—sync-db` e `—find-duplicates` |
| `db.py` | 348 | SQLite e migrações de esquema |
| `settings.py` | 329 | fusão de CLI + config.ini |
| `sync_playlist.py` | 306 | espelhamento de playlist |
| `playlist_import.py` | 273 | parser de exports de outras plataformas |
| `radar.py` | 206 | feed RSS de lançamentos |
| `watcher.py` | 141 | monitoramento de pasta |
| `musicbrainz.py` | 140 | MBID via ISRC |
| `constants.py`, `exceptions.py` | 13 / 22 | constantes e hierarquia de exceções |

—

## Como as opções são resolvidas

O ponto mais delicado da arquitetura. O `settings.py` funde três fontes:

```
padrões do código  →  config.ini  →  argumentos da CLI
                                     (vence)
```

A implementação usa uma sentinela `_MISSING` com os helpers `_merge_bool_opt_out()` e `_merge_bool_opt_in()`.

### Por que não é trivial

O padrão ingênuo é este:

```python
valor = getattr(args, “opcao”, False) or config.getboolean(“qobuz”, “opcao”)
```

E ele está **errado**. Se o `config.ini` diz `true` e o usuário passa a flag para desligar, o `or` faz o valor do config vencer de qualquer forma — tornando **impossível desligar pela CLI** algo que o arquivo liga.

Vários bugs históricos do tipo “essa flag não faz nada” vinham dessa raiz. O `—no-lrc-files`, por exemplo, era impossível de ativar porque o código lia um destino (`no_lrc_files`) que o argparse nunca cria — ele registra `dest=“lrc_files”` com `action=“store_false”` e `default=argparse.SUPPRESS`.

A sentinela resolve isso distinguindo três estados: **ligado explicitamente**, **desligado explicitamente** e **não informado**. Só no terceiro caso o `config.ini` é consultado.

Ao adicionar uma opção booleana nova, use os helpers. Não escreva o `or`.

—

## Concorrência

O projeto é `asyncio` com `httpx`.

- **Downloads paralelos** (`—max-workers`) usam workers coordenados por **locks por diretório**, evitando que dois workers escrevam na mesma pasta de álbum ao mesmo tempo.
- **Barras de progresso** são gerenciadas por um pool de posições, para não se sobrescreverem na tela.
- **Retentativas** de rede são responsabilidade do `tenacity`.
- **Toda a saída** passa pela camada `ui`, que serializa as escritas sob um lock único e as roteia via `tqdm.write` — assim o texto não é picado pelas barras. Veja [[Saída no Terminal]].

### O fallback segmentado

Quando a Akamai (CDN do Qobuz) bloqueia o download direto, o `downloader.py` passa a buscar o arquivo em **partes paralelas** (`—segment-workers`).

> Esse caminho estava quebrado desde sua introdução por um erro de desempacotamento — `G, C, O, R = GREEN, CYAN, OFF, RESET, YELLOW`, quatro nomes para cinco valores, levantando `ValueError` na primeira linha executável da função. Corrigido na 2.4.8.2.

—

## Camada de apresentação (`ui.py`)

Módulo introduzido na 2.4.8.2 para substituir três canais de saída descoordenados.

Exporta:

| Grupo | Funções |
|—|—|
| Sincronização | `print_lock`, `emit()`, `emit_always()` |
| Largura | `raw_width()`, `width()`, `progress_ncols()`, `layout()`, `is_narrow()` |
| Capacidade | `color_enabled()`, `c()`, glifos com fallback |
| Semântica | `ok()`, `step()`, `info()`, `warn()`, `error()`, `skip()`, `detail()`, `debug()` |
| Estrutura | `rule()`, `banner()`, `section()`, `kv()`, `header()`, `bar_gauge()`, `wrapped()`, `truncate()` |
| Configuração | `configure()`, `install_logging()`, `TqdmLoggingHandler` |

Pontos de quebra unificados: `NARROW=60`, `MEDIUM=90`. Largura entre 32 e 100 colunas, fallback 80×24.

**Ao escrever código novo, não use `print()` nem `logging` direto** — use as funções semânticas de `ui`. É isso que mantém a saída coerente e as barras de progresso intactas.

—

## Persistência

SQLite via `aiosqlite`, tabela `downloads` com chave primária **`(id, quality)`** — o mesmo álbum pode coexistir em qualidades diferentes. Detalhes em [[Manutenção da Biblioteca]].

O `create_db()` faz migração de esquema automática, incluindo bancos da v1 que não tinham colunas de qualidade, artista e álbum.

—

## Empacotamento

A **fonte de verdade é o `pyproject.toml`**.

Antes da 2.4.8.2 havia três fontes concorrentes — `pyproject.toml`, `setup.py` e `requirements.txt` — que já haviam divergido na prática (`Pillow>10.0.0` num, `Pillow>=10.0.0` nos outros; o primeiro **exclui** a 10.0.0). O `setup.py` foi reduzido a um shim, já que o build-backend é o `setuptools.build_meta` e ele lê o `[project]` do pyproject.

Para alterar dependências ou a versão mínima do Python, edite **somente o `pyproject.toml`**.

—

## Testes

Em `tests/`:

| Arquivo | O que faz |
|—|—|
| `test_terminal_width.py` | roda os comandos offline em 8 larguras e falha se alguma linha estourar |
| `test_ui_concurrency.py` | 6 threads × 40 mensagens concorrentes; verifica integridade da saída |
| `test_lyrics.py` | script manual de integração |

```bash
CONFIG_DIR=/caminho/para/config python tests/test_terminal_width.py
CONFIG_DIR=/caminho/para/config python tests/test_ui_concurrency.py
```

Não são testes pytest — `pytest` não está nas dependências. Migrar isso é uma melhoria pendente.

### Uma nota sobre validação entre versões

Ao testar compatibilidade com Python antigo, **use um interpretador real**. O `ast.parse(feature_version=...)` **não** detecta f-strings com sintaxe PEP 701 (aspas aninhadas do mesmo tipo), porque o tokenizer não é revertido junto. Foi assim que 15 ocorrências que quebravam todo Python anterior ao 3.12 passaram desapercebidas.

—

## Pontos frágeis conhecidos

Mapeados e ainda não resolvidos:

- `signal.signal(SIGINT, ...)` chamando `sys.exit(1)` de dentro de um handler em contexto asyncio.
- `asyncio.create_task(_async_check_updates())` nunca aguardado — pode ser cancelado silenciosamente.
- `check_for_updates` faz `tuple(map(int, version.split(“.”)))`, que quebra em tags não numéricas (mascarado por um `except` pelado).
- `-q/—quality` declara `type=int, choices=[5,6,7,27]`, mas o default vem do `config.ini` como **string** — `type` e `choices` não se aplicam a valores default.
- A correção de long-path do Windows e do diretório do iOS está copiada em três lugares.
- `color.py` lê o `config.ini` no momento do import (efeito colateral de módulo) e usa imports com alias (`WARNING as YELLOW`) que obscurecem a paleta.
- `emit_progress_json()` não tem evento `track_failed`.
- `charset_normalizer` continua no núcleo sem uso direto aparente no código — candidato a remoção numa próxima auditoria.
- `ui.warn()` quebra o corpo da mensagem, mas não o título; os títulos são curtos por convenção, com um teste que falha se alguém alongá-los.
- `ruff` com `—ignore=E501` reporta 336 avisos de estilo/complexidade: 48 números mágicos, 37 imports dentro de funções, 60 funções longas ou complexas. Nenhum é bug, mas indicam onde a manutenção dói.

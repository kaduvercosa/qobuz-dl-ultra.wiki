# Comandos

A ajuda incorporada é a referência da versão instalada: `qobuz-dl <comando> -h`. As opções globais `--perfil`, `--proxy`, `--quiet`, `--verbose`, `--no-color`, `--ui`, `--layout` e `--log-level` podem ser usadas com comandos aplicáveis. A referência completa mantida no repositório está em [`docs/COMANDOS.md`](https://github.com/kaduvercosa/qobuz-dl-ultra/blob/master/docs/COMANDOS.md).

## Fluxo principal

| Comando | Uso |
|---|---|
| `login` | Configura e valida autenticação; aceita `--email`, `--password`, `--token`, `--app-id`, `--app-secret`, `--quality` e `--relogin`. |
| `dl` | Baixa URLs, URIs, IDs ou termos de busca; aceita arquivo/lista, `--tipo`, qualidade, `--workers`, `--resume`, `--retry`, `--skip-existing`, `--dry-run`, `--list-only`, `--cover-only`, `--lyrics-only`, `--playlist-delta`, `--watch` e `--watch-interval`. |
| `fun` | Abre a interface interativa (`--ui textual` ou `--ui legacy`). |
| `search` | Pesquisa no catálogo (`--tipo`, `--limit`, `--json`, `--no-prompt`, `--play`). |
| `stream` | Resolve URL de streaming ou baixa uma faixa (`--download`, `--quality`, `--player`, `--play`, `--json`). |
| `inspect` | Mostra metadados de URL/ID ou arquivo local, incluindo qualidade real com `--deep` quando aplicável. |
| `links` | Gera `qobuz://`, `qobuz-dl://`, `udl://`, URL web e comandos de terminal. |

## Conta, descoberta e fila

| Comando | Uso |
|---|---|
| `account`, `whoami` | Mostra plano, país, limites e expiração da conta. |
| `favorites` | Lista favoritos e permite `--download`. |
| `purchases` | Lista compras e permite `--download`. |
| `discover` | Abre descoberta, charts, novidades e gêneros. |
| `artist`, `label`, `genre`, `mood`, `playlist`, `radio` | Navegam e baixam coleções do catálogo. |
| `queue`, `jobs` | Mostram e gerenciam fila persistente; suportam add/list/run/cancel/clear/export/import/retry conforme a ajuda. |
| `history`, `stats` | Mostram histórico, totais e estatísticas locais. |
| `completion` | Gera scripts de autocomplete para bash, zsh, fish ou PowerShell. |

## Biblioteca e manutenção

| Comando | Uso |
|---|---|
| `library scan/list/duplicates/organize/verify/repair` | Indexa, lista, encontra duplicados, reorganiza, verifica integridade e repara biblioteca. |
| `organize`, `dedupe`, `retag`, `verify`, `repair`, `clean`, `scan` | Atalhos diretos para operações de biblioteca. |
| `convert` | Converte arquivos locais entre formatos. |
| `normalize` | Aplica normalização de loudness/ReplayGain quando suportada. |
| `cover`, `lyrics`, `booklet` | Baixam ou reparam capa, letras e encartes. |
| `sync`, `backup`, `restore`, `export`, `import` | Sincronizam/exportam/importam dados locais e configurações. |
| `config`, `profile`, `doctor`, `update`, `version` | Configuração, perfis, diagnóstico, atualização e versão. |
| `cache`, `logs`, `temp`, `db`, `migrate` | Gerenciam cache, logs, temporários, banco local e migrações. |

> Alguns comandos dependem de extras opcionais ou de recursos da conta. Se um comando não aparecer na sua instalação, atualize o pacote e confira `qobuz-dl --help`.

## Exemplos

```bash
qobuz-dl login
qobuz-dl dl "https://play.qobuz.com/album/..." --quality 27
qobuz-dl dl --file links.txt --workers 4 --resume
qobuz-dl search "artist:Radiohead album:OK Computer" --tipo album
qobuz-dl inspect "https://play.qobuz.com/track/..." --deep
qobuz-dl library verify ~/Music --deep
qobuz-dl doctor
```

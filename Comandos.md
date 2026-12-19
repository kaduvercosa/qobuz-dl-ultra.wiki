# Comandos

Visão geral. Cada comando tem ajuda própria com `qobuz-dl <comando> -h`, e a referência completa está em [`docs/COMANDOS.md`](https://github.com/kaduvercosa/qobuz-dl-ultra/blob/master/docs/COMANDOS.md).

## Baixar

| Comando | O que faz |
|---|---|
| `dl <URL ou arquivo>` | baixa álbum, faixa, artista, playlist ou uma lista de URLs |
| `search` (aliases `interactive`, `i`, `fun`) | busca com seletor interativo; `Espaço` marca vários itens |
| `lucky <busca>` | baixa direto os primeiros resultados |
| `sp <URL> -d PASTA` | sincroniza uma playlist com uma pasta local |
| `fila baixar` | baixa a fila de links (o mesmo que `dl @fila`) |

## Biblioteca

| Comando | O que faz |
|---|---|
| `tags [PASTA]` | corrige tags e capas de arquivos já baixados |
| `lyrics [PASTA]` | completa letras locais, sem baixar o áudio de novo |
| `inspect [ARQUIVO_OU_PASTA]` | inspetor completo: dados técnicos, tags, capas, letras e autenticidade |
| `scan [PASTA]` | casa as pastas do disco com o catálogo local |
| `library` | status, faltantes, histórico, `review` e `reconcile` do catálogo |
| `sync-favorites` | compara seus favoritos com o catálogo e baixa o que falta |
| `artists` | revisa artistas seguidos e lançamentos novos |
| `watch [PASTA]` | observa a pasta e injeta letras em arquivos novos |

## Conta e configuração

`login`, `logout`, `user`, `config` (`get`, `set`, `path`, `preferencias`, `perfis`), `doctor`, `update`, `completion bash|zsh|fish`.

## Playlists de outras plataformas

`import-playlist` lê TXT, CSV e JSON, além de links públicos do ListenBrainz, Deezer e TIDAL. Use `--dry-run` para ver quantas faixas têm correspondência antes de baixar. `export-playlist` salva um manifesto JSON que o tidal-dl-ultra também importa.

## Flags de download mais usadas

| Flag | Efeito |
|---|---|
| `--dry-run` | lista o que seria baixado, sem gravar nada |
| `--tag-only` | reaplica tags em arquivos já baixados, sem baixar áudio |
| `--since 2020 --before 2021-06-30` | só lançamentos do intervalo |
| `-b blacklist.txt` | pula versões indesejadas (karaokê, tributo...) |
| `--delay 1` | modo cuidadoso: sequencial, com intervalo entre faixas |
| `--multi-tags` | separa artistas, compositores e gêneros em tags de verdade |
| `--with-credits` | força encarte e `Tracklist.txt` |
| `--booklet-only` | só capa, encarte e goodies em PDF |
| `--no-lrc-files` | letras só nas tags, sem arquivos `.lrc` |
| `--no-replaygain-tag` | arquivo bit-perfect, sem tags de volume |
| `--multiple-disc-one-dir` | vários discos na mesma pasta |
| `--playlist-as-albums` | playlist reparte cada faixa na pasta do álbum original |
| `--verify-download` | confere a integridade decodificando o áudio |
| `--limit-rate 2M` | limita a velocidade total |
| `--proxy URL` | usa um proxy (`http`, `https`, `socks5`) |
| `--perfil NOME` | usa outra conta, com config e bancos próprios |
| `--atalho` | modo para o Atalho do iOS ([[iOS e a-Shell]]) |

Eventos e hooks (`--events`, `--webhook`, `--ntfy`, `--rescan`, `--on-complete`) estão em [`docs/EVENTOS_E_HOOKS.md`](https://github.com/kaduvercosa/qobuz-dl-ultra/blob/master/docs/EVENTOS_E_HOOKS.md).

## Modo interativo

`qobuz-dl search` (ou `i`) abre a busca. A tela se adapta ao tamanho do terminal (celular, tablet e PC). `--ui` controla a densidade e `--layout` o layout do seletor. Detalhes em [`docs/MODO_INTERATIVO.md`](https://github.com/kaduvercosa/qobuz-dl-ultra/blob/master/docs/MODO_INTERATIVO.md).

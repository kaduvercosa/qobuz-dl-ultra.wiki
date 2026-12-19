# Biblioteca

O programa mantém um **catálogo local** (`library.db`) para responder: o que tenho na conta e o que tenho no disco? O mesmo catálogo, o mesmo banco de duplicatas e os mesmos nomes de pasta são usados pelo [tidal-dl-ultra](https://github.com/kaduvercosa/tidal-dl-ultra), então uma biblioteca mista funciona nos dois.

## Retomada e segurança do download

- Durante o download a pasta fica `[IN PROGRESS]`. Se algo falha, vira `[INCOMPLETE]` e a próxima execução baixa só o que faltou.
- O arquivo de áudio fica em `.part` e só ganha o nome final depois de conferir tamanho e resposta HTTP. Se a conexão cair, tenta continuar por `Range`.
- Cada álbum guarda uma sentinela `.streamrip.json` com o estado e a qualidade.
- Um banco de duplicatas (`qobuz_dl.db`) evita baixar de novo o que você já tem.
- O espaço livre em disco é conferido antes de cada download (`--no-check-storage` desliga).
- `--verify-download` decodifica o áudio para provar que o arquivo está íntegro.

## Catálogo, scan e favoritos

```bash
qobuz-dl sync-favorites                    # diff entre seus favoritos e o catálogo
qobuz-dl sync-favorites --download-new     # baixa o que foi favoritado desde a última vez
qobuz-dl scan "/musica"                    # casa pastas do disco com o catálogo (offline)
qobuz-dl scan --dry-run --json rel.json
qobuz-dl library                           # status; também: missing, history, reconcile, review
qobuz-dl artists                           # revisa artistas seguidos e lançamentos novos
```

Em biblioteca grande, rode primeiro `sync-favorites` (sem baixar), depois `scan`, e só então baixe o que falta.

O `scan` decide por: tag de ID do álbum, UPC, nome exato e, por último, correspondência aproximada. Só marca sozinho quando o resultado é único e a contagem de faixas bate. Dúvida vai para revisão manual. Pastas `[INCOMPLETE]` nunca viram "completas".

## Revisão segura

`qobuz-dl library review [PASTA]` verifica tags, capas, letras, temporários antigos e pastas vazias, **sem login, sem rede e sem alterar arquivos**.

```bash
qobuz-dl library review ~/Music
qobuz-dl library review ~/Music --report ~/review.html   # HTML/CSV, sem sobrescrever
qobuz-dl library review ~/Music --json
qobuz-dl library review ~/Music --duplicates --catalog   # análises opcionais
```

## Outras ferramentas

- `--sync-db PASTA`: restaura no banco os IDs das faixas que já estão na pasta.
- `--find-duplicates PASTA`: lista faixas repetidas por fingerprint de áudio (extra `duplicates` e programa `fpcalc`).
- `qobuz-dl dl URL --playlist-as-albums`: cada faixa da playlist vai para a pasta do álbum original.

Detalhes completos em [`docs/BIBLIOTECA.md`](https://github.com/kaduvercosa/qobuz-dl-ultra/blob/master/docs/BIBLIOTECA.md).

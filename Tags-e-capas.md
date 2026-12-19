# Tags e capas

## O que é gravado

Título, artista, álbum, faixa/disco, data, ISRC, UPC (`BARCODE`), gravadora, copyright, créditos (letrista, produtor, mixagem, engenharia, arranjo), dados de música clássica (regente, conjunto, obra), ReplayGain, IDs e links do Qobuz, capa e letra. Cada `no_*_tag` do `config.ini` (ou flag `--no-*-tag`) desliga uma delas.

## Multi-tags

`--multi-tags` (ou `multi_value_tags`) separa artistas, compositores e demais campos multivalorados em tags de verdade, em vez de uma string única com separador.

Nomes com vírgula, como `Tyler, The Creator` ou `Earth, Wind & Fire`, **não** são divididos. Há uma lista embutida, e artistas que o Qobuz entrega como entrada estruturada com vírgula também são protegidos. Para incluir outros:

```ini
artists_with_comma = Tyler, The Creator; Earth, Wind & Fire
```

## Preservação por padrão

Regravar tags **nunca** troca um valor existente por vazio: só substitui quando há valor novo. Numeração, capa e linhas suas no comentário são preservadas. As exceções são deliberadas: `EXPLICIT` e `COMPILATION` somem quando a faixa não é explícita/coletânea, e desligar uma tag com `--no-*-tag` remove essa tag do arquivo.

## Tags retroativas

```bash
qobuz-dl tags "PASTA"                 # corrige tags e capas pela API atual (precisa de login)
qobuz-dl tags --offline "PASTA"       # só normaliza o que já está nos arquivos, sem rede nem login
qobuz-dl tags --limit 100 "PASTA"     # no máximo 100 arquivos
qobuz-dl tags --dry-run "PASTA"       # mostra as diferenças por campo, sem gravar
qobuz-dl inspect arquivo.flac --comparar   # o que o `tags` mudaria, para um arquivo
```

## Capa Apple HQ

Com `og_cover = true` (padrão), a capa vem da Apple Music na maior resolução disponível, com prova de identidade por UPC/ISRC (duração, posição, número de faixas e lista de faixas; a imagem também é comparada quando o Pillow está instalado). Sem correspondência confiável, vale a capa do Qobuz. Isso também grava os links do Apple Music nas tags. Com `og_cover = false`, usa só a capa do Qobuz.

## Qualidade real

A qualidade exibida e gravada é sempre a real: o probe do arquivo ou o stream entregue, nunca o teto do nível configurado. Álbum misto mostra explícito na pasta, por exemplo `[FLAC 24/96 · 16/44.1]`. Sem fonte confiável, o programa diz `qualidade desconhecida` em vez de inventar.

## ReplayGain e MusicBrainz

- ReplayGain vem do Qobuz. Para um arquivo estritamente bit-perfect, use `--no-replaygain-tag`.
- `--musicbrainz` (ou `musicbrainz = true`) grava `MUSICBRAINZ_TRACKID`, `MUSICBRAINZ_ALBUMID` e `MUSICBRAINZ_ARTISTID`, e só quando título, versão, álbum e artista conferem.

## Arquivos auxiliares

`<Álbum> - Tracklist.txt` (créditos e letras), `.report.json` + `report.html` na pasta e `collection_index.jsonl` ao lado do banco. `--with-credits` força o encarte mesmo com `no_credits = true`.

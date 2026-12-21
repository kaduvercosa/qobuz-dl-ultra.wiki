# Qualidade real do conteúdo

A qualidade mostrada é sempre a **real de cada faixa** — probe do arquivo
acima do stream entregue — em terminal, rótulos, resumo, tags e nome da
pasta. Nunca é o teto do nível configurado nem o máximo do catálogo
disfarçado de entregue. Sem fonte confiável, o programa diz
`qualidade desconhecida` em vez de inventar.

## Qualidade pedida × entregue

Níveis pedidos (`-q`/`quality`/`default_quality`): `5` = MP3 320,
`6` = FLAC 16/44,1, `7` = FLAC 24 até 96 kHz, `27` = FLAC 24 acima de
96 kHz. Pedir 27 não promete 192 kHz: entrega o que o conteúdo tem.

- **Faixa**: sempre a qualidade real dela.
- **Álbum**: o cabeçalho mostra `Qualidade pedida` e `Máx. no catálogo`
  rotulados (com `nem todas as faixas` quando o catálogo é misto), sem
  apresentar a maior faixa como o álbum inteiro.
- **Playlist/lote**: mostram a qualidade pedida; o resumo agrupa pela
  qualidade real (uniforme: uma linha; misto: uma linha por qualidade com
  contagem, da maior para a menor). Diagnóstico só aparece com
  divergência real (fallback/restrição).
- **Busca**: não inventa `24b/96kHz`/`16b/44.1kHz` sem o dado do catálogo.
- **Faixa já existente**: rotulada pela qualidade gravada (probe/banco),
  sem prometer teto.

## Pasta com bits e taxa

A pasta do álbum é corrigida no fim (completo, parcial ou retry, havendo
ao menos uma faixa conhecida) com bits **e taxa**: uniforme
`[FLAC 24/96]`, misto `[FLAC 24/192 · 24/96]`, acima de 3 qualidades
distintas `[FLAC misto]`. Com alguma desconhecida, a tag descreve as
conhecidas e resumo/sentinela mostram o grupo desconhecido; nenhuma
conhecida, sem tag falsa. Playlist normal continua sem qualidade na
pasta. Pasta antiga `[FLAC 24]` é adotada e migrada sem baixar de novo
(só quando inequívoca); renomeio nunca sobrescreve destino ocupado.

Nos templates: `{quality_tag}` é o agregado real,
`{bit_depth}`/`{sampling_rate}` só quando uniforme (misto: vazios, sem
espaço órfão), `{quality}` é o tier real uniforme ou `MIXED`; no nome da
faixa os placeholders são da qualidade real dela. Veja
[[Biblioteca-e-templates]].

## Fallback e COMMENT

Se a qualidade pedida não existir, o padrão é baixar a melhor disponível
(`allow_quality_fallback`); com `allow_quality_fallback = false` ou
`--no-fallback`, o item é pulado — falha de rede/servidor não desce a
qualidade em silêncio. O entregue propaga para resumo, pasta, banco,
sentinela, histórico e nome da faixa.

No `COMMENT`, a qualidade é a real; o máximo do catálogo vai rotulado à
parte (`Máx. no Qobuz:`), e se o probe falhar a qualidade sai como
desconhecida preservando a linha real já gravada. Para conferir uma
biblioteca: `qobuz-dl inspect PASTA --auditar` (veja
[[Inspect-COMMENT-e-links]]).

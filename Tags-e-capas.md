# Tags e capas

## Metadados e formatos

As tags são escritas em arquivos de áudio suportados pelo pipeline, incluindo FLAC, MP3 e M4A. Os campos podem incluir título, artistas, álbum, numeração de faixa/disco, data, ISRC, UPC/código de barras, gravadora, copyright, créditos, informações clássicas, ReplayGain, IDs e links do Qobuz, capa e letra. A ajuda de `dl -h` lista as opções `--no-*-tag` para omitir campos. `--multi-tags` divide valores múltiplos em campos individuais; `--no-multi-tags` desativa o comportamento para uma execução. Nomes configurados em `artists_with_comma` não são divididos por vírgula. O mapeamento de gêneros também normaliza os gêneros franceses conhecidos para termos em inglês; valores sem correspondência permanecem como vieram.

Regravar tags preserva valores existentes quando o novo valor está vazio. Há exceções deliberadas para marcadores explícitos/coletânea e para tags desativadas expressamente por `--no-*-tag`. `--continuous-track-numbers` muda o número de faixa em álbuns multidisco, mas mantém os campos de disco.

## Tagger retroativo

```bash
qobuz-dl tags "~/Music" --dry-run
qobuz-dl tags "~/Music" --offline
qobuz-dl tags "~/Music" --limit 100
qobuz-dl tags "~/Music" --tags-only
qobuz-dl tags "~/Music" --covers-only
qobuz-dl tags "~/Music" --calcular-replaygain
qobuz-dl inspect "~/Music/faixa.flac" --comparar
```

O modo padrão corrige tags e tenta trocar capas quando encontra correspondência validada. Em geral precisa de login e rede. `--offline` apenas normaliza dados que já estão nos arquivos e não consulta Qobuz ou Apple. `--tags-only` evita a consulta à Apple; `--covers-only` evita regravar as demais tags. `--dry-run` simula as alterações e mostra diferenças sem gravar nos arquivos.

As execuções reais mantêm journal dos metadados alterados; `--undo-list` lista execuções e `--undo` restaura a mais recente ou a selecionada. `--resume` continua execução interrompida; `--incremental` processa arquivos novos ou modificados. `--undo-force` permite restaurar mesmo quando o arquivo mudou depois. Faça backup próprio antes de processar bibliotecas importantes. `--report` gera relatório HTML/CSV de problemas de tags e capas; `--suggest-names` sugere nomes com vírgulas a partir de tags locais.

`--calcular-replaygain` usa FFmpeg localmente para preencher campos de ganho/pico ausentes ou zerados. Valores válidos existentes são preservados; o cálculo segue EBU R128 a -18 LUFS. Requer FFmpeg.

## Capas Apple Music

Com `og_cover` ativado (padrão), o projeto tenta obter capa Apple Music/iTunes em resolução maior. A identidade é validada para confirmar a mesma gravação e edição, com dados do lançamento e da faixa, incluindo UPC/ISRC quando disponíveis. Busca textual sozinha não basta para substituir capa sem prova. Quando não há correspondência confiável, mantém a capa do Qobuz ou a capa local existente. `og_cover = false` escolhe somente a capa do Qobuz. `--no-cover` desativa a busca de arte. As chaves `saved_art_size` e `embedded_art_size` controlam tamanho de capa gravada e embutida.

O Pillow é opcional e usado para recompactar arte acima do limite FLAC de 16 MB. Instale o extra `covers` se necessário; no ambiente sem Pillow, a disponibilidade de FFmpeg pode permitir a recompactação alternativa.

## MusicBrainz e arquivos auxiliares

`--musicbrainz` ou `musicbrainz = true` grava IDs de faixa, álbum e artista apenas quando os dados correspondem; a consulta acrescenta cerca de um segundo por faixa. Arquivos auxiliares podem incluir `cover.jpg`, tracklist/créditos, relatórios `.report.json` e `report.html`, manifestos e `.m3u`, dependendo das opções e do tipo de download. `--booklet-only` baixa arte, encarte e PDFs de goodies sem faixas de áudio. `--with-credits` força a geração do material de créditos.

Detalhes de organização e recuperação em [[Biblioteca]]; modelos de nome em [[Configuração]].

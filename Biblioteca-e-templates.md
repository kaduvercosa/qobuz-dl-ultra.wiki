# Biblioteca, tags, letras e templates

O que o programa faz com a biblioteca já baixada e como ela se mantém;
o detalhe fino vive no repositório (`docs/BIBLIOTECA.md`,
`docs/TEMPLATES.md`, `docs/EVENTOS_E_HOOKS.md`, `docs/FUNCIONALIDADES.md`).
O banco de downloads, o catálogo `library.db`, a pasta e os journals são
locais ao perfil ativo — não são sincronização remota entre instalações.

## Downloads repetidos, integridade e retomada

- Antes de baixar, o programa confere o índice local e a biblioteca;
  arquivo encontrado pela identidade Qobuz/qualidade adequada pode ser
  reutilizado. `--no-db` ignora o banco no download; `--purge`/`-p` apaga
  o banco de IDs — use conscientemente, pois elimina o histórico local de
  deduplicação.
- Álbum em execução usa os estados `[IN PROGRESS]` e `[INCOMPLETE]`; se
  houver interrupção ou faixa pendente, a nova tentativa reaproveita a
  pasta e tenta o que falta. O áudio grava em arquivo temporário antes do
  nome final e a transferência HTTP retoma dados quando servidor e
  resposta permitem.
- Relatório por álbum registra falhas e puladas; `qobuz-dl retry [PASTA]`
  tenta de novo os pendentes. `--verify-download` verifica/decodeia cada
  faixa com FFmpeg; a checagem de espaço livre é padrão
  (`--no-check-storage` desativa). As sentinelas `.streamrip.json`
  registram o estado do álbum para reconciliação com o catálogo.
- Falha local de armazenamento não é falha de rede nem muda o destino
  (veja [[Configuração]] e [[Solução-de-problemas]]).

## Manutenção local

| Comando | O que faz |
| :--- | :--- |
| `scan` (`library-scan`) | Casa a pasta com o catálogo (ID, UPC, nome, fuzzy) e grava sentinelas |
| `library` (`lib`) | Status/manutenção do catálogo local; `library review` audita tags, capas, letras, temporários e pastas vazias sem API nem alterações (`--duplicates`/`--catalog` opcionais; relatório nunca sobrescreve arquivo existente) |
| `tags` | Regrava/corrige tags e capa (Apple/iTunes quando validada); `--report`, `--suggest-names`, `--calcular-replaygain` (EBU R128, preservando valores válidos), `--offline` (só local, sem rede/login), `--limit N`, `--covers-only` |
| `lyrics` | Injeta letras/traduções faltantes (sincronizadas quando há); `--force`, `--limit N` |
| `organize` (`rename`) | Reaplica `folder_format`/`track_format` sem rede; `--dry-run` revisa, `--undo` restaura |
| `duplicates` (`dups`) | Acha repetidas e diz qual cópia fica; `--mover` leva sobras para `_duplicatas` (sem apagar), `--desfazer` devolve, `--por-isrc`, `--versoes`, `--historico` |
| `cleanup` (`clean`) | Temporários abandonados e pastas vazias; simula por padrão, `--apagar` remove |
| `stats` | Estatísticas da biblioteca e dos downloads |
| `artists` (`artist-review`) | Artistas seguidos em ordem alfabética ou sorteio para revisar |
| `sync-db` | Restaura no banco os IDs das faixas já numa pasta |
| `sync-favorites` (`sf`) | Favoritos da conta × catálogo local, baixando o que falta |
| `sync-playlist` (`sp`) | Pasta local × playlist do Qobuz (baixa o que falta, remove o que saiu) |
| `import-playlist` (`ip`) / `export-playlist` | Importa (ListenBrainz, Deezer, TIDAL, TXT/CSV/JSON; ISRC exato) / exporta manifesto JSON |
| `fila` | Fila de links do Atalho do iOS: adicionar, listar, nome, repetir, limpar, baixar |
| `watch` | Observa a pasta e injeta letras em arquivos novos (extra `watch`) |

### Catálogo, scan e favoritos

```bash
qobuz-dl sync-favorites
qobuz-dl sync-favorites --download-new
qobuz-dl sync-favorites --download-missing --limit 20 -y
qobuz-dl scan "~/Music"
qobuz-dl scan --dry-run --json relatorio.json
qobuz-dl library
qobuz-dl library missing
qobuz-dl library history
qobuz-dl library reconcile "~/Music" --dry-run
qobuz-dl artists
```

`sync-favorites` consulta os favoritos da conta e compara com o catálogo:
`--download-new` limita aos novos desde a sincronização e
`--download-missing` pede todos os favoritos ainda não completos no disco.
`scan` associa pastas por ID de álbum, UPC, nome e correspondência
aproximada, com revisão das dúvidas; `--dry-run` não grava alterações.
`library review [PASTA]` é auditoria local somente leitura: `--report`
salva relatório HTML/CSV, `--json` produz JSON, `--duplicates` inclui
análise de duplicatas e `--catalog` compara sentinelas com o catálogo. Os
mutáveis `library reset-stuck` e `library unmark ID` destravam ou
desmarcam registros. `artists` ajuda a descobrir lançamentos novos e
revisar artistas seguidos.

### Playlists, organização e arquivos antigos

```bash
qobuz-dl sp "<URL da playlist>" -d "~/Music/Playlist"
qobuz-dl organize --dry-run --show-files "~/Music"
qobuz-dl organize "~/Music"
qobuz-dl organize --undo-list
qobuz-dl organize --undo
qobuz-dl sync-db "~/Music"
```

`sync-playlist` compara a playlist do Qobuz com a pasta local e reconcilia
as diferenças. `organize` reaplica os formatos de pasta/arquivo usando as
tags locais, sem consultar a API — inclusive reorganizando as pastas
existentes para a regra atual da pasta só com o artista principal
(veja Templates, abaixo); rode `organize --dry-run` antes para ver o
que mudaria: a prévia é somente leitura, a execução
registra os movimentos em journal para `--undo`, destino existente nunca é
sobrescrito e playlists ficam fora por padrão (`--include-playlists`
inclui). O journal não substitui um backup independente. `sync-db`
(também `--sync-db`) reconstrói no banco de downloads os IDs extraíveis
dos arquivos locais. Em `duplicates`, `--por-isrc` agrupa gravações com o
mesmo ISRC, `--versoes` só informa versões que não são duplicatas
idênticas, `--mover` leva as cópias excedentes para `_duplicatas` sem
apagar e `--desfazer` usa o registro de movimentos. `cleanup` simula a
remoção de temporários antigos e pastas vazias e só apaga com `--apagar`.
A busca por fingerprint é `--find-duplicates` e requer o extra
`duplicates` mais o `fpcalc`.

### Journals de tags e letras (retomar e desfazer)

`tags` e `lyrics` mantêm estado de progresso para trabalhos grandes:
`--resume` prossegue uma execução interrompida, `--incremental` ignora
arquivos já processados que não mudaram, `--dry-run` não grava o progresso
da execução, `--undo-list` lista os journals e `--undo` restaura a
execução mais recente ou a identificada. Se um arquivo foi modificado
depois da execução, a reversão segura o preserva e reporta o conflito;
`--undo-force` força a restauração. Faça backup próprio antes de processar
bibliotecas importantes.

### Tags e capas

Tags vão para os formatos do pipeline (FLAC, MP3, M4A): título, artistas,
álbum, numeração de faixa/disco, data, ISRC, UPC/código de barras,
gravadora, copyright, créditos, campos de música clássica, ReplayGain,
IDs e links do Qobuz, capa e letra. A ajuda de `dl -h` lista os
`--no-*-tag` que omitem campos. `--multi-tags` divide valores múltiplos em
tags individuais (`--no-multi-tags` desativa numa execução); nomes em
`artists_with_comma` não são divididos por vírgula. Gêneros franceses
conhecidos são normalizados para termos em inglês; sem correspondência,
ficam como vieram. `--continuous-track-numbers` muda o número de faixa em
multidisco mantendo os campos de disco.

```bash
qobuz-dl tags "~/Music" --dry-run
qobuz-dl tags "~/Music" --offline
qobuz-dl tags "~/Music" --limit 100
qobuz-dl tags "~/Music" --tags-only
qobuz-dl tags "~/Music" --covers-only
qobuz-dl tags "~/Music" --calcular-replaygain
qobuz-dl inspect "~/Music/faixa.flac" --comparar
```

O padrão corrige tags e tenta trocar a capa quando encontra
correspondência validada (em geral precisa de login e rede). `--offline`
só normaliza o que já está nos arquivos, sem consultar Qobuz ou Apple;
`--tags-only` evita a consulta à Apple; `--covers-only` evita regravar as
demais tags; `--dry-run` simula e mostra as diferenças sem gravar.
`--report` gera relatório HTML/CSV de problemas de tags e capas e
`--suggest-names` sugere nomes com vírgulas a partir das tags locais.
`--calcular-replaygain` usa o FFmpeg local para preencher ganho/pico
ausentes ou zerados (EBU R128 a -18 LUFS), preservando valores válidos
existentes; requer FFmpeg.

Capas: com `og_cover` ligado (padrão), tenta capa Apple Music/iTunes em
resolução maior, validando a identidade da mesma gravação/edição com dados
do lançamento e da faixa, incluindo UPC/ISRC quando disponíveis — busca
textual sozinha não basta para substituir sem prova. Sem correspondência
confiável, mantém a capa do Qobuz ou a local existente. `og_cover = false`
escolhe só a do Qobuz; `--no-cover` desativa a busca de arte;
`saved_art_size`/`embedded_art_size` controlam o tamanho da capa gravada e
da embutida. No download, a capa é buscada uma vez por álbum e
reutilizada nas faixas dele (playlist agrupa por álbum; faixa avulsa
busca só a dela), com aviso único por álbum no terminal — veja
[[Desempenho-e-paralelismo]]. O Pillow (extra `covers`) recompõe arte acima do limite de
16 MB do bloco FLAC; sem Pillow, o FFmpeg disponível pode permitir a
recompactação alternativa.

`--musicbrainz` (ou `musicbrainz = true`) grava IDs de faixa, álbum e
artista só quando os dados correspondem; a consulta acrescenta cerca de um
segundo por faixa. Arquivos auxiliares podem incluir `cover.jpg`,
tracklist/créditos, relatórios `.report.json` e `report.html`, manifestos
e `.m3u`, conforme opções e tipo de download; encartes incluem tracklist,
créditos e PDFs oficiais quando disponíveis. `--booklet-only` baixa arte,
encarte e PDFs de goodies sem áudio; `--with-credits` força o material de
créditos.

### Letras

Letras sincronizadas têm formato e local configuráveis (2.8.3):
`lyrics_format = lrc|ttml|ambos` ×
`lyrics_location = embutida|arquivo|ambos`. O padrão é `lrc` +
`embutida`, com original e tradução no mesmo timestamp — formato
confirmado no Neutron Player. TTML pode ir embutido (`LYRICS_TTML`)
e/ou em arquivo `.ttml` ao lado; players que priorizam a letra embutida
podem ignorar o sidecar. `lyrics_word_sync` é independente: desligado
mantém o LRC principal por linha, e o TTML preserva tempos por palavra
quando a fonte os traz. A busca ocorre ao baixar quando letras estão
habilitadas e `--no-lyrics` desativa numa execução. Controlam:
`lyrics`, `lyrics_providers`, `lyrics_translation_lang`,
`lyrics_word_sync`, `lyrics_format`, `lyrics_location`, `embed_lyrics`,
`save_lrc` (o legado `lyrics_ttml` é migrado).

A cascata inclui Qobuz, LrcRed, BetterLyrics, BiniLyrics, Musixmatch,
Unison, LyricsPlus, SimpMusic, LRCLIB, KuGou e Megalobiz; restrinja com
`--provedor`/`--lyrics-provider` ou `lyrics_providers` (fontes aceitas:
`qobuz`, `lrcred`, `betterlyrics`, `binilyrics`, `lyricsplus`, `simpmusic`,
`musixmatch`, `lrclib`, `unison`, `kugou`, `megalobiz`). O programa exige
sincronização: fonte só com texto sem timestamps não é usada.
`lyrics_translation_lang` escolhe o idioma da tradução (`pt` no modelo de
configuração); tradução humana só é aproveitada quando a fonte a fornece
sincronizada e compatível, e **tradução humana de qualquer provedor
sempre vence**. Sem nenhuma tradução humana, entra — só se você ligar —
a **tradução automática opt-in** (2.7.12, padrão desligada:
`lyrics_auto_translation = true`, flag `--lyrics-auto-translation` nos
downloads, no retroativo `lyrics` e no `watch`, ou no assistente). Ela
usa o Google Tradutor web não oficial: as linhas da letra são enviadas
ao Google, e o `COMMENT` marca `tradução automática` para não se
confundir com humana. Bilíngue com essa marca nunca é rebaixada nem
apagada por resultado vazio; só é trocada por tradução humana. `QOBUZ_DL_MXM_TRADUCAO=off` desliga só a consulta de tradução
do Musixmatch. SimpMusic só é consultado quando há um YouTube video ID nos
metadados. Sincronia por palavra pode ser mantida com
`--lyrics-word-sync`; muitos players mostram só a sincronia por linha.

| Opção | Resultado |
| :--- | :--- |
| `--no-lrc-files` | Desliga os `.lrc` externos |
| `--no-embed-lyrics` | Não embute a letra no áudio |
| `embed_lyrics = false` | Mantém só a saída externa, se habilitada |
| `--no-lyrics` | Não procura nem injeta letras nesta sessão |

Pausa instrumental: a linha `♪ ♪ ♪` só é inserida em letra do Qobuz
quando ele registra linha vazia entre versos e o intervalo real é de pelo
menos 3 segundos; letras de outras fontes não recebem o marcador
automaticamente.

```bash
qobuz-dl lyrics "~/Music"
qobuz-dl lyrics --dry-run "~/Music"
qobuz-dl lyrics --force "~/Music"
qobuz-dl lyrics --limit 50 --max-workers 3 "~/Music"
qobuz-dl lyrics --refazer-pausas --dry-run "~/Music"
qobuz-dl lyrics --undo-list
qobuz-dl lyrics --undo
```

`lyrics` completa arquivos existentes sem baixar áudio; `--force`
substitui letras existentes e `--dry-run` não grava letras, `.lrc` nem
progresso (retomar/desfazer: journals, acima). `--refazer-pausas` é modo
separado: corrige marcadores antigos do Qobuz sem inserir letras ausentes
nem substituir as de outros provedores, e não combina com `--resume` nem
`--incremental`. Para arquivos novos automaticamente, `qobuz-dl watch
PASTA` (extra `watch`).

Regras que valem em tudo: qualidade mostrada é a real do conteúdo (veja
[[Qualidade-real]]) e valor existente nunca é apagado com vazio — só
substituído por valor novo (exceções deliberadas: `EXPLICIT`/`COMPILATION`
somem quando não se aplicam, e desligar tag com `--no-*-tag` remove a tag).

## Templates de pasta e arquivo

`folder_format`/`fallback_folder_format` (pasta; `/` cria subpastas) e
`track_format`/`multiple_disc_track_format` (arquivo, sem `/`), no
`config.ini` ou por flag (`-ff`/`-fbff`/`-tf`). Padrão de pasta:
`{release_type}/{album_artist} - {album_title} ({year}) [{quality_tag}]`.
Receitas completas: `docs/TEMPLATES.md` e o painel **Chaves de formato**
no fim de `qobuz-dl dl --help`. `{quality_tag}` é o agregado real (ex.:
`FLAC 24/96`); `{bit_depth}`/`{sampling_rate}` só no uniforme. Para
reaplicar formatos a uma biblioteca existente, `qobuz-dl organize
--dry-run` antes de executar. Pasta que já existe não renomeia sozinha
no download: quem reorganiza as existentes (inclusive para a pasta só
com o artista principal) é o `organize`. Se dois álbuns homônimos
(mesmo título e 1º artista, IDs diferentes) calcularem a mesma pasta, o
segundo não mistura com o primeiro: vai para pasta com o ID no nome
(ex.: `Ao Vivo [123] [FLAC 24/96]/`), conferindo a identidade da pasta
existente pela sentinela ou pela tag do álbum.

Regras de sintaxe e validação:

- Sintaxe `{variavel}` do `str.format` do Python; chaves literais dobram:
  `{{{barcode}}}` resulta em `{1234567890123}`.
- Pasta e faixa têm conjuntos distintos: variável só de álbum
  (`{label}`, `{upc}`, `{quality_tag}`) não vale em `track_format`;
  formatação inválida gera aviso e fallback para o formato padrão.
- `{track_number}` e `{disc_number}` já são texto com zero à esquerda
  (`01`, `02`) — não use `{track_number:02d}`.
- Cada componente do caminho é limpo dos caracteres não aceitos pelo
  sistema e encurtado se passar de 120 caracteres.
- `{album_title}` já inclui a versão quando necessário; use
  `{album_title_base}{version_tag}` para controlar onde ela aparece, sem
  repetir.

Variáveis de pasta (`folder_format`/`fallback_folder_format`):

| Variável | Valor |
| :--- | :--- |
| `{album_artist}` | **Só o 1º artista principal** do álbum na pasta (2.7.12; compilação continua `Various Artists`, nome com vírgula fica intacto) |
| `{artist}` | **Só o 1º artista principal** na pasta (tags/créditos/arquivo continuam com todos) |
| `{album_title}`, `{album}` | Título do álbum, com a versão quando aplicável |
| `{album_title_base}` | Título sem a versão |
| `{album_version}` | Versão (ex.: `Deluxe`), ou vazio |
| `{version_tag}` | ` - <versão>` ou vazio |
| `{album_id}`, `{album_url}` | ID e URL do álbum no Qobuz |
| `{album_genre}`, `{album_composer}` | Gênero e compositor do álbum |
| `{label}` | Gravadora (separadores comuns normalizados) |
| `{copyright}` | Texto de copyright |
| `{upc}`, `{barcode}` | Código de barras (equivalentes) |
| `{release_date}`, `{year}` | Data `AAAA-MM-DD` e ano |
| `{release_type}`, `{media_type}` | Tipo de lançamento (Album, EP, Single…) |
| `{format}` | Formato (FLAC ou MP3) |
| `{bit_depth}`, `{sampling_rate}` | Bits e amostragem em kHz (só uniforme; veja [[Qualidade-real]]) |
| `{quality_tag}` | Rótulo real de formato/qualidade (ex.: `FLAC 24/96`, `MP3`) |
| `{disc_count}`, `{track_count}` | Quantidade de discos e faixas |
| `{explicit}`, `{ExplicitFlag}` | `🅴` se houver aviso parental; senão vazio |

Variáveis de faixa (`track_format`/`multiple_disc_track_format`):

| Variável | Valor |
| :--- | :--- |
| `{track_number}` | Número da faixa com dois dígitos (por disco no nome) |
| `{disc_number}` | Número do disco com dois dígitos |
| `{track_title}`, `{tracktitle}` | Título da faixa, com versão quando aplicável |
| `{track_title_base}` | Título sem versão |
| `{version}` | Versão da faixa ou vazio |
| `{track_artist}`, `{artist}` | Artista da faixa |
| `{album_artist}`, `{albumartist}` | Artista do álbum |
| `{track_composer}` | Compositor da faixa |
| `{track_id}` | ID da faixa no Qobuz |
| `{isrc}` | Código ISRC |
| `{album_title}` / `{album_title_base}` | Álbum com/sem versão |
| `{year}`, `{release_date}` | Ano e data de lançamento da faixa |
| `{bit_depth}`, `{sampling_rate}` | Bits e amostragem reais da faixa |
| `{explicit}`, `{ExplicitFlag}` | `🅴` se houver aviso parental; senão vazio |

Exemplos:

```ini
# Tipo de lançamento e qualidade
folder_format = {release_type}/{album_artist} - {album_title} ({year}) [{quality_tag}]

# Pastas por gênero e artista; versão sem duplicar o título
folder_format = {album_genre}/{album_artist}/{album_title_base}{version_tag} ({year})

# Código de barras entre chaves literais
folder_format = {album_artist} - {album_title} {{{barcode}}}

# Artista da faixa e ISRC no nome do áudio
track_format = {track_number} - {track_title} - {track_artist} [{isrc}]

# Discos numa pasta-base única
multiple_disc_one_dir = true
multiple_disc_track_format = {disc_number}.{track_number} - {track_title_base}
```

No aviso de inicialização, `{albumartist}` em `track_format` pode ser
apontado como desconhecido embora o valor ainda seja aceito.

## Eventos e hooks

Tudo desligado por padrão. Vale para os comandos que baixam (`dl`,
`lucky`, `search`, `sync-playlist`, `import-playlist`, `sync-favorites`,
`retry`); manutenção como `tags` e `stats` não dispara hooks. Também dá
para configurar no `config.ini` ou por variáveis `QOBUZ_DL_...`
(precedência: flag > ambiente > config; exemplo comentado em
`docs/config.example.ini`). Credenciais de hook não passam pelo
`config set` e a exibição de configuração as mascara — grave no INI
protegido ou use variável de ambiente (prefira isso a flags, visíveis na
lista de processos). Falha de hook/webhook/notificação gera aviso e não
cancela o download; Ctrl+C grava `sessao_concluida` com
`interrompida: true`, sem novas chamadas de rede nem hooks; sem nenhum
lançamento processado, não há hook de fim, rescan, webhook nem ntfy de
sessão.

### Canais de saída

```bash
qobuz-dl dl "URL" --progress-json        # progresso de faixas, JSON por linha no stdout
qobuz-dl dl "URL" --events eventos.ndjson # eventos em NDJSON (append)
qobuz-dl dl "URL" --events -              # eventos no stderr
```

`--progress-json` pode se misturar à saída visual; `--events` é canal
separado (arquivo em append, ou stderr com `-`) e também alimenta os
hooks — se abrir/gravar o arquivo falhar, a emissão desliga com aviso e o
download continua. Cada linha é um objeto JSON independente: esquema
`v: 1`, `ts` em ISO 8601 UTC e `evento`; campos adicionais podem surgir na
mesma versão, mudança de significado exige nova versão.

| Evento | Quando | Campos principais |
| :--- | :--- | :--- |
| `sessao_iniciada` | Começo do comando | `comando`, `versao` |
| `lancamento_iniciado` | Primeira vez que uma pasta é processada | `pasta`, `tipo`, `titulo`, `artista`, `id`, `faixas` |
| `faixa` | Cada faixa muda de estado | `pasta`, `numero`, `id`, `titulo`, `artista`, `situacao`, `motivo`, `nova` |
| `lancamento_concluido` | Conclusão de álbum/faixa/playlist | `pasta`, `tipo`, `titulo`, `artista`, `id`, `url`, `completo`, `resumo`, `faixas_novas`, `qualidade` |
| `sessao_concluida` | Fim da execução | `ok`, `interrompida`, `duracao_s`, `lancamentos`, `lancamentos_incompletos`, `faixas_novas`, `faixas_falhas`, `faixas_puladas` |

Em `faixa`, `situacao` é `concluido`, `pulada` ou `falha`; `nova` só é
verdadeiro para áudio baixado nesta execução (preexistente pode vir
concluído com `nova: false`). `resumo` agrega `total`, `concluidas`,
`puladas`, `falhas` e `pendentes`. Caminhos podem começar com
`[IN PROGRESS]` e terminar sem prefixo ou com `[INCOMPLETE]` — correlacione
pelo ID do lançamento, ignorando os prefixos.

### Hooks de comando

```bash
qobuz-dl dl "URL" --on-complete 'notify-send "$QOBUZ_DL_ARTISTA" "$QOBUZ_DL_TITULO"'
qobuz-dl dl "URL" --on-error 'echo "$QOBUZ_DL_JSON" >> ~/falhas.jsonl'
qobuz-dl dl "URL" --on-finish 'echo "$QOBUZ_DL_FAIXAS_NOVAS" >> ~/novas.txt'
```

`--on-complete` roda uma vez por lançamento completo, `--on-error` por
lançamento incompleto e `--on-finish` uma vez ao fim, quando algum
lançamento foi processado. Executa no shell, sequencialmente, dentro da
pasta do lançamento quando disponível, com o objeto do evento completo
também no stdin. Variáveis: `QOBUZ_DL_EVENTO`, `QOBUZ_DL_TITULO`,
`QOBUZ_DL_ARTISTA`, `QOBUZ_DL_PASTA`, `QOBUZ_DL_ID`, `QOBUZ_DL_URL`,
`QOBUZ_DL_TIPO`, `QOBUZ_DL_COMPLETO`, `QOBUZ_DL_QUALIDADE`,
`QOBUZ_DL_FAIXAS_TOTAL`, `QOBUZ_DL_FAIXAS_OK`, `QOBUZ_DL_FAIXAS_FALHAS`,
`QOBUZ_DL_FAIXAS_PULADAS`, `QOBUZ_DL_FAIXAS_NOVAS`, `QOBUZ_DL_JSON` (e, no
fim, as de sessão `QOBUZ_DL_OK`, `QOBUZ_DL_LANCAMENTOS`,
`QOBUZ_DL_DURACAO_S`). Use as variáveis entre aspas em vez de interpolar
títulos no comando, para aspas/`;`/`$(...)` ficarem fora do código shell.
Hook é comando local com os privilégios do usuário: só configure comandos
confiáveis. Prazo padrão de 60 s por comando (`hook_timeout`, 1–600 s);
timeout ou retorno ≠ 0 gera aviso sem interromper o download. No a-Shell,
`--on-*` não funciona (iOS não cria processos).

### Webhook, ntfy e reescaneamento

- `--webhook URL`: POST com `Content-Type: application/json`. Padrão:
  `lancamento_concluido` e `sessao_concluida` (`webhook_events` escolhe
  outros; `faixa` é uma requisição por faixa — escolha sabendo o volume).
  Com `webhook_secret`, o corpo bruto é assinado com HMAC-SHA256 no
  cabeçalho `X-Qobuz-DL-Signature: sha256=<hex>`.
- `--ntfy topico`: publica em `ntfy.sh` ou aceita URL completa de servidor
  próprio; `ntfy_token` autentica tópicos privados. Padrão no fim da
  sessão (`ntfy_events` seleciona outros); sessão com falhas usa
  prioridade maior e a tag `warning`.
- `--rescan navidrome,plex,jellyfin`: varredura uma vez ao fim da sessão,
  só quando houve faixa nova; `subsonic` também é aceito (Navidrome,
  Gonic e compatíveis). Configuração: `subsonic_url`, `subsonic_user`,
  `subsonic_password`; `plex_url`, `plex_token`, `plex_section`;
  `jellyfin_url`, `jellyfin_api_key`. Cada servidor falha isoladamente e a
  URL com token não é impressa. Roon e Emby não são opções do `--rescan`.

Chaves de configuração: `events_file`, `on_complete`, `on_error`,
`on_finish`, `hook_timeout`, `hook_http_timeout` (timeout HTTP padrão de
10 s), `webhook_url`, `webhook_secret`, `webhook_events`, `ntfy`,
`ntfy_token`, `ntfy_events`, `rescan` e as credenciais dos servidores.
URLs de webhook e tópicos ntfy podem funcionar como credenciais — trate
tokens/senhas de ntfy, Subsonic, Plex e Jellyfin como segredos. Em Docker,
configure segredos sem publicá-los no repositório e proteja o volume de
configuração. Referência: `docs/EVENTOS_E_HOOKS.md` no repositório.

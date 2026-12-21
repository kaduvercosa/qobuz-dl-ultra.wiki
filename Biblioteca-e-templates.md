# Biblioteca e templates

Depois de baixar, o `qobuz-dl-ultra` pode organizar a coleção para você: renomear no padrão, mover para a estrutura de pastas certa, completar capas e letras, e — se você quiser — corrigir tags em massa. Esta página explica as operações de biblioteca e o sistema de templates que nomeia arquivos e pastas.

> ⚠️ Operações em massa alteram muitos arquivos. Comece sempre com `--dry-run` (simulação) e, quando disponível, com o backup de tags. Veja [[Solução-de-problemas]] se algo sair do padrão.

## Templates: como os nomes são montados

Os templates abaixo são os usados em `config.ini` (`folder_format`, `track_format`, `playlist_format` e `multiple_disc_prefix`; veja [[Configuração]]). As variáveis entre chaves são substituídas pelos dados do álbum/faixa. Na tabela, `{artist}` representa o artista da faixa e `{albumartist}` o artista do álbum; as chaves canônicas do `config.ini` são `{artist_name}`, `{album_artist_name}`, `{album_title}`, `{track_title}`, `{track_number}`, `{disc_number}`, `{album_year}`/`{release_year}`, `{genre}`, `{label}` e `{isrc}`.

| Variável | Significado |
|---|---|
| `{artist}` | Artista da faixa |
| `{albumartist}` | Artista do álbum |
| `{album}` | Nome do álbum |
| `{title}` | Título da faixa |
| `{tracknumber}` | Número da faixa |
| `{discnumber}` | Número do disco |
| `{year}` | Ano de lançamento |
| `{genre}` | Gênero |
| `{quality}` | Qualidade (ex.: `FLAC`, `MP3 320`) |
| `{label}` | Gravadora |
| `{isrc}` | Código ISRC |
| `{composer}` | Compositor |

Exemplo de template de pasta + arquivo:

```text
{albumartist}/{year} - {album}/{tracknumber} - {title}
```

Isso produz algo como:

```text
Daft Punk/2013 - Random Access Memories/01 - Give Life Back to Music.flac
```

### Regras de segurança dos templates

- Caracteres inválidos para o sistema de arquivos (`/`, `:`, `*`, `?` etc.) são substituídos automaticamente.
- Nomes muito longos são truncados de forma segura, preservando a extensão.
- Em álbuns com vários discos, `{discnumber}` evita colisão de faixas com o mesmo número.
- Variáveis vazias não quebram o caminho: o template é limpo de separadores duplicados.

## Organizar a biblioteca existente

```bash
qobuz-dl library organize ~/Musica --dry-run
qobuz-dl organize ~/Musica --dry-run   # atalho equivalente
```

O `library organize` (atalho `organize`) lê as tags dos arquivos já baixados e propõe mover/renomear cada um conforme o template configurado. Com `--dry-run`, nada é alterado: você vê a lista de movimentos antes.

Sem `--dry-run`, os arquivos são movidos. Pastas que ficarem vazias podem ser removidas com a opção correspondente (veja `qobuz-dl library organize --help`).

## Completar capas e letras que faltam

```bash
qobuz-dl library repair ~/Musica --dry-run
qobuz-dl repair ~/Musica --dry-run   # atalho equivalente
```

O reparo de biblioteca procura álbuns sem capa (`cover.jpg`) ou faixas sem letra e tenta completar a partir do catálogo, sem baixar o áudio de novo. Veja também [[Inspect-COMMENT-e-links]] para diagnosticar o que falta em cada arquivo.

## Corrigir tags em massa

```bash
qobuz-dl retag ~/Musica --dry-run
```

O `retag` regrava as tags a partir dos metadados oficiais do álbum, corrigindo grafias, anos e gêneros inconsistentes. Antes de gravar, um backup das tags originais é criado quando a opção está ativa, para você poder desfazer.

## Detectar duplicados

```bash
qobuz-dl library duplicates ~/Musica
qobuz-dl dedupe ~/Musica --dry-run   # atalho equivalente
```

O `library duplicates` (atalho `dedupe`) encontra faixas repetidas (mesmo ISRC ou mesmo título/artista/duração) e mostra quais cópias seriam removidas, mantendo a de maior qualidade. Nada é apagado sem a sua confirmação fora do `--dry-run`.

## Boas práticas

1. Rode `--dry-run` primeiro e leia o plano inteiro.
2. Faça backup da pasta antes da primeira reorganização grande.
3. Defina o template uma vez na configuração (veja [[Configuração]]) para downloads novos e biblioteca antiga ficarem consistentes.
4. Depois de organizar, rode um `inspect` de amostra para conferir tags e capas.

## Biblioteca local: índice, busca e verificação

A biblioteca local é um índice SQLite dos arquivos baixados ou já existentes. Ela não substitui os arquivos de áudio; serve para buscar, detectar duplicatas, organizar, verificar integridade e gerar relatórios rapidamente.

```bash
qobuz-dl library scan ~/Music
qobuz-dl library list --format table
qobuz-dl library list --search "Miles Davis" --format json
qobuz-dl library duplicates --by isrc
qobuz-dl library verify ~/Music --deep
qobuz-dl library organize ~/Music --dry-run
qobuz-dl library repair ~/Music --dry-run
```

O `scan` lê tags e informações técnicas, registra caminho, tamanho, hash quando aplicável, qualidade, ISRC, capa e letras. Arquivos movidos ou apagados podem ser reconciliados em uma nova varredura. O `verify` confere presença, legibilidade, duração, formato e, com `--deep`, integridade do fluxo de áudio e divergências de qualidade.

Atalhos diretos também existem para operações frequentes: `scan`, `organize`, `dedupe`, `retag`, `verify`, `repair` e `clean`. Antes de reorganizar ou reparar em massa, use `--dry-run`, confira o plano e mantenha backup. Veja [[Configuração]] para templates e [[Inspect-COMMENT-e-links]] para qualidade real e COMMENT.

## Templates detalhados

Templates definem pastas e nomes de arquivo. Os padrões são:

```ini
folder_format = {album_artist_name}/{album_title} ({release_year}) [{bit_depth}B-{sampling_rate}kHz]
track_format = {track_number}. {track_title}
playlist_format = {playlist_name}
multiple_disc_prefix = Disc {disc_number}
```

Exemplo de resultado:

```text
Pink Floyd/The Dark Side of the Moon (1973) [24B-192kHz]/01. Speak to Me.flac
```

### Variáveis disponíveis

| Variável | Exemplo |
|---|---|
| `{artist_name}` | David Bowie |
| `{album_artist_name}` | David Bowie |
| `{album_title}` | Heroes |
| `{track_title}` | Heroes |
| `{track_number}` | 03 |
| `{disc_number}` | 1 |
| `{release_year}` / `{album_year}` | 1977 |
| `{genre}` | Rock |
| `{label}` | Parlophone |
| `{bit_depth}` | 24 |
| `{sampling_rate}` | 192 |
| `{isrc}` | GBAYE7700216 |
| `{playlist_name}` | Favoritas |
| `{playlist_owner}` | Nome do dono |

Formatos mais elaborados:

```ini
folder_format = {genre}/{album_artist_name}/{release_year} - {album_title}
track_format = {disc_number}-{track_number} {artist_name} - {track_title}
```

Caracteres inválidos para o sistema de arquivos são sanitizados. Evite `/` dentro de valores esperados e teste com `--dry-run` ou com um álbum pequeno antes de aplicar à biblioteca inteira. Em álbuns multidisco, `multiple_disc_prefix` cria subpastas como `Disc 1` e `Disc 2` quando essa opção está ativa.

## Letras

O qobuz-dl-ultra pode baixar letras sincronizadas ou simples quando disponíveis para a faixa e para a conta, salvando arquivos `.lrc` ao lado do áudio e/ou embutindo a letra nas tags, conforme a configuração.

```bash
qobuz-dl dl "https://play.qobuz.com/album/..." --lyrics-only
qobuz-dl lyrics ~/Music/Artista/Album
qobuz-dl config set lyrics_enabled true
qobuz-dl config set lyrics_embed true
```

A disponibilidade varia por catálogo, região e direitos. Letras sincronizadas usam marcações de tempo LRC; quando só há texto simples, o arquivo pode não acompanhar a reprodução linha a linha. Se uma letra estiver errada ou ausente, verifique a faixa no serviço e use `inspect` para confirmar ISRC e versão do álbum. Não confunda edições diferentes com o mesmo título.

Para reparar uma biblioteca existente, execute primeiro em modo de simulação quando o comando oferecer `--dry-run` e confira quais arquivos seriam criados ou substituídos.

## Tags e capas

Durante o download, o programa grava metadados no arquivo e pode salvar capa e encarte na pasta do álbum. Em FLAC, usa comentários Vorbis; em MP3, ID3.

Campos comuns incluem título, artista, artista do álbum, álbum, número da faixa/disco, ano, gênero, compositor, gravadora, ISRC, copyright, código de barras/UPC quando disponível e COMMENT com qualidade real. Veja [[Inspect-COMMENT-e-links]].

```bash
qobuz-dl dl "https://play.qobuz.com/album/..." --cover-only
qobuz-dl cover ~/Music/Artista/Album
qobuz-dl booklet "https://play.qobuz.com/album/..."
qobuz-dl retag ~/Music/Artista/Album --dry-run
```

A capa embutida e o arquivo `cover.jpg` são independentes: alguns players preferem a imagem da pasta, outros leem a tag. Encartes em PDF só existem para parte do catálogo. Antes de regravar tags em massa, faça backup e use `--dry-run`; álbuns com vários artistas exigem atenção ao campo artista do álbum para não fragmentar pastas.

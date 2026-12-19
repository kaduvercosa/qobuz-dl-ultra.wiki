# Modelos de nomes de pastas e faixas

Os formatos podem ser passados por flag ou salvos no `config.ini`:

| Configuração | Flag | Uso |
|---|---|---|
| `folder_format` | `-ff`, `--folder-format` | caminho da pasta do álbum |
| `fallback_folder_format` | `-fbff`, `--fallback-folder-format` | formato de pasta alternativo se o principal falhar |
| `track_format` | `-tf`, `--track-format` | nome do arquivo de áudio |
| `multiple_disc_track_format` | `--multiple-disc-track-format` | nome do arquivo multidisco quando os discos ficam numa pasta só |

Use `/` em `folder_format` para criar subpastas. `track_format` só define o nome de arquivo. Para reaplicar os formatos a uma biblioteca já existente, use `qobuz-dl organize --dry-run` antes de executar [[Biblioteca|a organização]].

## Regras de sintaxe e validação

- A sintaxe usa `{variavel}` do `str.format` do Python. Para chaves literais, dobre os caracteres: `{{{barcode}}}` resulta em `{1234567890123}`.
- Folder e faixa têm conjuntos distintos. Uma variável disponível só no álbum, como `{label}`, `{upc}` ou `{quality_tag}`, não pode ser usada em `track_format`; a formatação inválida aciona aviso e fallback para o formato padrão.
- `{track_number}` e `{disc_number}` já são texto com zero à esquerda (`01`, `02`). Não use especificação numérica como `{track_number:02d}`.
- Cada componente do caminho é limpo para remover caracteres não aceitos pelo sistema operacional e encurtado se exceder 120 caracteres.
- `{album_title}` já inclui a versão quando necessário. Use `{album_title_base}{version_tag}` para controlar onde aparece, evitando repetição.

## Variáveis de pasta

Estas chaves valem para `folder_format` e `fallback_folder_format`.

| Variável | Valor |
|---|---|
| `{album_artist}` | Artista do álbum, inclusive artistas múltiplos |
| `{artist}` | Artista principal informado pelo Qobuz |
| `{album_title}`, `{album}` | Título do álbum, com a versão quando aplicável |
| `{album_title_base}` | Título do álbum sem a versão |
| `{album_version}` | Versão, como `Deluxe` ou `Live in Heidelberg`, ou vazio |
| `{version_tag}` | ` - <versão>` ou vazio |
| `{album_id}`, `{album_url}` | Identificador e URL do álbum Qobuz |
| `{album_genre}`, `{album_composer}` | Gênero e compositor do álbum |
| `{label}` | Gravadora; separadores comuns são normalizados |
| `{copyright}` | Texto de copyright |
| `{upc}`, `{barcode}` | Código de barras; são equivalentes |
| `{release_date}`, `{year}` | Data `AAAA-MM-DD` e ano |
| `{release_type}`, `{media_type}` | Tipo de lançamento, como Album, EP ou Single |
| `{format}` | Formato, como FLAC ou MP3 |
| `{bit_depth}`, `{sampling_rate}` | Profundidade em bits e amostragem em kHz |
| `{quality_tag}` | Rótulo do formato/qualidade, como `FLAC 24` ou `MP3` |
| `{disc_count}`, `{track_count}` | Quantidade de discos e faixas |
| `{explicit}`, `{ExplicitFlag}` | Marcador `🅴` se o álbum tiver aviso parental; caso contrário, vazio |

## Variáveis de faixa

Estas chaves valem para `track_format` e `multiple_disc_track_format`.

| Variável | Valor |
|---|---|
| `{track_number}` | Número da faixa com dois dígitos; por disco no nome de arquivo |
| `{disc_number}` | Número do disco com dois dígitos |
| `{track_title}`, `{tracktitle}` | Título da faixa, incluindo versão quando aplicável |
| `{track_title_base}` | Título sem versão |
| `{version}` | Versão da faixa ou vazio |
| `{track_artist}`, `{artist}` | Artista da faixa |
| `{album_artist}`, `{albumartist}` | Artista do álbum |
| `{track_composer}` | Compositor da faixa |
| `{track_id}` | ID da faixa no Qobuz |
| `{isrc}` | Código ISRC |
| `{album_title}` | Título do álbum, com versão quando aplicável |
| `{album_title_base}` | Título do álbum sem a versão |
| `{year}`, `{release_date}` | Ano e data de lançamento da faixa |
| `{bit_depth}`, `{sampling_rate}` | Valores máximos de profundidade e amostragem da faixa |
| `{explicit}`, `{ExplicitFlag}` | Marcador `🅴` se a faixa tiver aviso parental; caso contrário, vazio |

## Exemplos

```ini
# Tipo de lançamento e qualidade
folder_format = {release_type}/{album_artist} - {album_title} ({year}) [{quality_tag}]

# Pastas por gênero e artista; versão sem duplicar o título
folder_format = {album_genre}/{album_artist}/{album_title_base}{version_tag} ({year})

# Código de barras entre chaves literais
folder_format = {album_artist} - {album_title} {{{barcode}}}

# Artista da faixa e identificador ISRC no nome do áudio
track_format = {track_number} - {track_title} - {track_artist} [{isrc}]

# Discos numa pasta-base única
multiple_disc_one_dir = true
multiple_disc_track_format = {disc_number}.{track_number} - {track_title_base}
```

No aviso de inicialização, `{albumartist}` em `track_format` pode ser apontado como desconhecido embora o valor ainda seja aceito. Para casos não cobertos aqui, consulte [`docs/TEMPLATES.md`](https://github.com/kaduvercosa/qobuz-dl-ultra/blob/master/docs/TEMPLATES.md) e a ajuda de `qobuz-dl dl -h`.

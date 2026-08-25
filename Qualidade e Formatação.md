# Qualidade e Formatação

## Qualidade de áudio

| Valor | Formato | Descrição |
|---|---|---|
| `5` | MP3 320 kbps | com perda |
| `6` | FLAC 16 bit / 44,1 kHz | lossless, qualidade de CD |
| `7` | FLAC 24 bit até 96 kHz | Hi-Res |
| `27` | FLAC 24 bit acima de 96 kHz | Hi-Res máximo |

```bash
qobuz-dl dl <url> -q 27
```

### Fallback

Por padrão, se a qualidade pedida não existir, o programa baixa **a melhor disponível abaixo dela**.

Com `--no-fallback`, o item é **pulado** em vez de rebaixado. É o que você quer ao montar uma coleção estritamente Hi-Res.

> Nem todo álbum tem 24 bits. Pedir `-q 27` numa discografia antiga significa, na prática, receber quase tudo em `6` (com fallback) ou quase nada (sem fallback). Use `--dry-run` para ver a decisão antes.

Se um download "não trouxe nada", `--no-fallback` é a primeira suspeita — veja [[Solução de Problemas]].

---

## Formato de pasta

```bash
-ff "{album_artist}/{year} - {album_title} [{bit_depth}B-{sampling_rate}kHz]"
```

Você pode usar `/` para criar **subdiretórios**.

### Chaves disponíveis

| | | | |
|---|---|---|---|
| `album_id` | `album_url` | `album_title` | `album_title_base` |
| `album_artist` | `album_genre` | `album_composer` | `label` |
| `copyright` | `upc` | `barcode` | `release_date` |
| `year` | `media_type` | `format` | `bit_depth` |
| `sampling_rate` | `album_version` | `disc_count` | `track_count` |

### Fallback de formato

```bash
-fbff "{album_artist} - {album_title}"
```

Usado quando o formato principal falha — tipicamente porque uma chave está ausente nos metadados daquele álbum. Se você usa um `-ff` com muitas chaves opcionais (`{barcode}`, `{album_composer}`), defina um `-fbff` simples.

---

## Formato de faixa

```bash
-tf "{track_number} - {track_artist} - {track_title}"
```

### Chaves disponíveis

| | | | |
|---|---|---|---|
| `album_title` | `album_title_base` | `album_artist` | `track_id` |
| `track_artist` | `track_composer` | `track_number` | `isrc` |
| `bit_depth` | `sampling_rate` | `track_title` | `track_title_base` |
| `version` | `year` | `disc_number` | `release_date` |

### `_base` versus normal

`album_title` e `track_title` incluem a versão: "Kind of Blue (Remastered 2011)". As variantes `album_title_base` e `track_title_base` trazem só o título limpo: "Kind of Blue".

Use `_base` quando quiser pastas curtas e coloque a versão separadamente com `{album_version}`.

---

## Caracteres inválidos

O nome de arquivo não pode conter caracteres proibidos pelo sistema de arquivos (`:`, `?`, `*`, `/`, `\`, `<`, `>`, `|`, `"`). O programa limpa isso automaticamente.

A opção `legacy_charmap` no `config.ini` controla o comportamento:

| Valor | Efeito |
|---|---|
| `false` (padrão) | converte para equivalentes de **largura total** (`：`, `？`), preservando a aparência do título |
| `true` | remove os caracteres |

A conversão para largura total é mais bonita, mas gera nomes com caracteres fora do ASCII — o que pode incomodar em sistemas de arquivos antigos ou sincronização com dispositivos limitados. Nesses casos, `legacy_charmap = true`.

---

## Múltiplos discos

| Flag | Padrão | Efeito |
|---|---|---|
| `--multiple-disc-prefix` | `CD` | prefixo das subpastas de disco |
| `--multiple-disc-one-dir` | desligado | joga todos os discos numa pasta única |
| `--multiple-disc-track-format` | — | formato de faixa específico para caixas |

Com `--multiple-disc-one-dir`, inclua `{disc_number}` no formato de faixa para não ter colisão de nomes entre discos.

---

## Capas e encartes

| Flag | Efeito |
|---|---|
| `-e`, `--embed-art` | embute a capa no arquivo de áudio |
| `--og-cover` | baixa a capa na resolução original |
| `--no-cover` | não baixa capa nenhuma |
| `--embedded-art-size` | `50`, `100`, `150`, `300`, `600`, `max`, `org` |
| `--saved-art-size` | idem, para o arquivo de capa na pasta |
| `--booklet-only` | baixa somente o encarte digital e PDFs extras |

### O limite de 16 MB do FLAC

O FLAC tem limite de **16 MB** para imagem embutida. Quando a capa original excede isso, o programa usa o **Pillow** para recompactá-la automaticamente até caber — é por isso que o Pillow é dependência do projeto.

Se você quer capas grandes na pasta mas leves dentro do arquivo:

```bash
--og-cover --saved-art-size org --embedded-art-size 600
```

### Encartes

Álbuns do Qobuz frequentemente trazem **Digital Booklet em PDF**, baixado junto automaticamente. Para pegar só os encartes de uma discografia inteira sem o áudio:

```bash
qobuz-dl dl <url-do-artista> --booklet-only
```

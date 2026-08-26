# Metadados e Tags

O ponto forte do projeto. Cada campo tem uma flag `--no-*-tag` para desligar individualmente.

## Campos

### Identificação

`--no-album-artist-tag` · `--no-album-title-tag` · `--no-track-artist-tag` · `--no-track-title-tag` · `--no-track-number-tag` · `--no-track-total-tag` · `--no-disc-number-tag` · `--no-disc-total-tag`

### Editorial

`--no-release-date-tag` · `--no-media-type-tag` · `--no-genre-tag` · `--no-composer-tag` · `--no-copyright-tag` · `--no-label-tag` · `--no-explicit-tag`

### Identificadores

| Flag | Campo |
|---|---|
| `--no-upc-tag` | UPC / código de barras do álbum |
| `--no-isrc-tag` | ISRC, o código internacional da gravação |
| `--no-album-url-tag` | a URL do Qobuz, gravada na própria tag |

O **ISRC** é a chave que permite o enriquecimento via MusicBrainz. A **URL do Qobuz** e o ID da faixa gravados nas tags são o que possibilita o `--sync-db` reconstruir o banco e o comando `lyrics` saber qual faixa buscar. Desligar esses campos economiza alguns bytes e quebra funcionalidades importantes — não recomendado.

### Áudio

`--no-replaygain-tag` desliga o [ReplayGain](https://en.wikipedia.org/wiki/ReplayGain), o ganho de normalização que evita saltos de volume entre álbuns diferentes.

---

## Tags multi-valor

Campos como gênero chegam do Qobuz separados por vírgula: `”Jazz, Bebop, Cool Jazz”`.

| Flag | Resultado |
|---|---|
| `--multi-tags` | três campos de tag separados |
| `--no-multi-tags` | uma string única (sobrepõe o `config.ini`) |

Players e bibliotecas modernas (Navidrome, Plex, Jellyfin, Picard) tratam múltiplos campos corretamente e permitem filtrar por cada gênero. Softwares antigos podem só ler o primeiro valor.

Configuração permanente: `multi_value_tags` no `config.ini`.

---

## MusicBrainz

```bash
qobuz-dl dl <url> --musicbrainz

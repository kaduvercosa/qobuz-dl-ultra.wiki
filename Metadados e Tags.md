# Metadados e Tags

O ponto forte do projeto. Cada campo tem uma flag `—no-*-tag` para desligar individualmente.

## Campos

### Identificação

`—no-album-artist-tag` · `—no-album-title-tag` · `—no-track-artist-tag` · `—no-track-title-tag` · `—no-track-number-tag` · `—no-track-total-tag` · `—no-disc-number-tag` · `—no-disc-total-tag`

### Editorial

`—no-release-date-tag` · `—no-media-type-tag` · `—no-genre-tag` · `—no-composer-tag` · `—no-copyright-tag` · `—no-label-tag` · `—no-explicit-tag`

### Identificadores

| Flag | Campo |
|—|—|
| `—no-upc-tag` | UPC / código de barras do álbum |
| `—no-isrc-tag` | ISRC, o código internacional da gravação |
| `—no-album-url-tag` | a URL do Qobuz, gravada na própria tag |

O **ISRC** é a chave que permite o enriquecimento via MusicBrainz. A **URL do Qobuz** e o ID da faixa gravados nas tags são o que possibilita o `—sync-db` reconstruir o banco e o comando `lyrics` saber qual faixa buscar. Desligar esses campos economiza alguns bytes e quebra funcionalidades importantes — não recomendado.

### Áudio

`—no-replaygain-tag` desliga o [ReplayGain](https://en.wikipedia.org/wiki/ReplayGain), o ganho de normalização que evita saltos de volume entre álbuns diferentes.

—

## Tags multi-valor

Campos como gênero chegam do Qobuz separados por vírgula: `”Jazz, Bebop, Cool Jazz”`.

| Flag | Resultado |
|—|—|
| `—multi-tags` | três campos de tag separados |
| `—no-multi-tags` | uma string única (sobrepõe o `config.ini`) |

Players e bibliotecas modernas (Navidrome, Plex, Jellyfin, Picard) tratam múltiplos campos corretamente e permitem filtrar por cada gênero. Softwares antigos podem só ler o primeiro valor.

Configuração permanente: `multi_value_tags` no `config.ini`.

—

## MusicBrainz

```bash
qobuz-dl dl <url> —musicbrainz
```

Consulta o MusicBrainz pelo **ISRC** de cada faixa e embute os MBIDs (identificadores canônicos).

Isso conecta a sua biblioteca ao ecossistema de ferramentas que usa o [MusicBrainz](https://musicbrainz.org/) como referência: Picard, Beets, Navidrome, Lidarr. Com MBIDs presentes, essas ferramentas identificam suas faixas sem depender de correspondência por texto.

**Custo:** cerca de 1 segundo por faixa e dependência de internet. Numa discografia de 500 faixas, isso são uns 8 minutos extras.

—

## Créditos e notas

O programa gera um arquivo **`Digital Booklet.txt`** com créditos completos e notas do álbum — músicos, engenheiros, estúdio, produção.

| Flag | Efeito |
|—|—|
| `—no-credits` | não gera o arquivo |
| `—with-credits` | força a geração, sobrepondo o `config.ini` |

Para música clássica e jazz isso é especialmente valioso: os créditos de sidemen e a informação de sessão raramente cabem nas tags.

—

## Idioma dos metadados

Por padrão, o idioma é **forçado para inglês** para manter consistência na biblioteca — evitando que o mesmo artista apareça com grafias diferentes conforme o mercado do lançamento.

```bash
—native-lang
```

Desativa isso e traz os metadados no idioma nativo da conta. Útil se você tem uma biblioteca predominantemente de um mercado específico — por exemplo trilhas japonesas, em que os títulos originais importam.

—

## Reprocessar tags sem baixar de novo

```bash
qobuz-dl dl minha-lista.txt —tag-only —multi-tags —musicbrainz
```

`—tag-only` reaplica as tags nos arquivos que já estão em disco, **sem baixar nada**, e pula os ausentes. É o caminho para aplicar uma mudança de preferência à biblioteca inteira sem gastar banda.

## Verificar integridade real

```bash
qobuz-dl dl <url> —verify-download
```

Depois de cada faixa, decodifica o arquivo com `ffmpeg` para detectar **corrupção real no áudio** — não apenas falha na escrita das tags. Requer `ffmpeg` no PATH (ou em `$APPDIR/bin`, no a-Shell). A presença é verificada uma vez na inicialização: se faltar, a verificação de integridade é **pulada com um aviso só** e o download continua — antes você recebia uma mensagem de falha por faixa, o que parecia áudio corrompido.

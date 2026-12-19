# Configuração

O arquivo `config.ini` guarda preferências na seção `[qobuz]`. Para localizar e consultar opções:

```bash
qobuz-dl config path
qobuz-dl config
qobuz-dl config get quality
qobuz-dl config set quality 6
qobuz-dl config preferencias
qobuz-dl config perfis
```

`config set` valida opções e valores conhecidos, conserva comentários existentes e não aceita gravar credenciais. `config reset` recria o arquivo; `config completar` acrescenta as opções padrão ausentes. Um modelo comentado está em [`docs/config.example.ini`](https://github.com/kaduvercosa/qobuz-dl-ultra/blob/master/docs/config.example.ini).

## Precedência e nomes compatíveis

Quando uma opção oferece esses mecanismos, a flag de linha de comando prevalece sobre a variável de ambiente, que prevalece sobre `config.ini`, e depois vem o padrão do programa. A precedência e as variáveis disponíveis podem variar por opção; confira o comentário da chave no modelo ou a ajuda do comando. Os nomes canônicos incluem `quality`, `directory`, `allow_quality_fallback`, `save_lrc`, `lyrics`, `save_cover_file` e `multi_value_tags`. Nomes legados, como `default_quality`, `default_folder`, `no_fallback` e `no_lrc_files`, continuam sendo lidos.

## Opções comuns

| Chave | Função |
|---|---|
| `directory` | biblioteca de download; aceita caminho absoluto, `~` e, no a-Shell, os caminhos descritos em [[iOS e a-Shell]] |
| `quality`, `allow_quality_fallback` | qualidade pedida e comportamento quando não está disponível |
| `folder_format`, `fallback_folder_format`, `track_format` | modelos de pasta e arquivo; variáveis diferentes para cada um |
| `multiple_disc_prefix`, `multiple_disc_one_dir`, `multiple_disc_track_format`, `continuous_track_numbers` | organização e numeração multidisco |
| `lyrics`, `lyrics_providers`, `lyrics_translation_lang`, `lyrics_word_sync`, `embed_lyrics`, `save_lrc` | consulta, idioma e gravação de letras |
| `save_cover_file`, `embed_art`, `og_cover`, `saved_art_size`, `embedded_art_size` | gravação, fonte e tamanho de capas |
| `multi_value_tags`, `artists_with_comma`, `musicbrainz` | campos multivalorados, proteção de nomes com vírgulas e IDs MusicBrainz |
| `max_workers`, `segment_workers`, `download_parts`, `adaptive_workers`, `delay`, `limit_rate` | concorrência e rede |
| `blacklist` | arquivo de termos para filtrar lançamentos |
| `since_date`, `before_date` | intervalo de lançamento |
| `disable_keyring` | guarda o token fora do Keyring, em `credentials.json` com permissão `0600` |
| `interactive_layout`, `interactive_sort_date`, `interactive_skip_quality` | apresentação e seleção interativas |
| `proxy` | proxy HTTP(S) ou SOCKS |

## Destino e fallback de armazenamento

Para cada download, `-d`/`--directory` tem precedência sobre `directory` no `config.ini`. O programa cria o destino escolhido se ele ainda não existir e testa a escrita gravando e removendo um pequeno arquivo de prova. Uma pasta ausente não provoca fallback enquanto puder ser criada e testada.

Se o caminho preferido — inclusive um destino local, externo ou `icloud:` — não puder ser resolvido, criado ou gravado, o programa prepara o diretório padrão da plataforma e tenta o download ali. Fora do iOS, esse padrão é `Qobuz Downloads`, relativo ao diretório de trabalho atual. No iOS/a-Shell, vale o resolvedor existente para `QOBUZ_DL_IOS_HOME`; normalmente o caminho efetivo é `~/Documents/Qobuz Downloads`. O aviso informa o motivo e o caminho usado. A troca vale só para aquela operação e não altera `config.ini`.

O diretório padrão também é criado e testado. Se não estiver disponível, o comando termina com erro explícito sobre o destino escolhido e o padrão. Uma falha local de I/O depois do início da gravação, como `ENOSPC`, é erro de armazenamento, não de rede: não aciona fallback de qualidade ou download segmentado e não troca nem reinicia o destino. Libere espaço ou corrija o problema e repita o comando no mesmo local; arquivos parciais não contam como faixas concluídas. Para os caminhos `icloud:` e os limites de sincronização do iCloud, veja [[iOS e a-Shell]].

`--no-*` em linha de comando pode prevalecer sobre uma opção de configuração. Formatos, chaves de tags e opções específicas estão em [[Comandos]], [[Tags e capas]] e [[Letras]].

## Modelos de nomes

`-ff`/`--folder-format` e `folder_format` aceitam subpastas com `/`; `-tf`/`--track-format` só nomeia o arquivo. Exemplo:

```ini
folder_format = {release_type}/{album_artist} - {album_title} ({year}) [{quality_tag}]
track_format = {track_number}. {track_title_base} {explicit}
```

Esses identificadores são ilustrativos; valide o conjunto disponível com `qobuz-dl dl -h` ou consulte [`docs/TEMPLATES.md`](https://github.com/kaduvercosa/qobuz-dl-ultra/blob/master/docs/TEMPLATES.md). A biblioteca existente pode ser renomeada com `organize`; veja [[Biblioteca]].

## Vários perfis

Cada perfil mantém configuração, credenciais, bancos e fila separados. O diretório de músicas é definido na configuração de cada perfil.

```bash
qobuz-dl --perfil trabalho dl "<URL>"
qobuz-dl config perfis
export QOBUZ_DL_PROFILE=trabalho
```

`--profile` é o alias em inglês. Um perfil novo inicia o assistente na primeira utilização.

## Variáveis de ambiente

Entre as variáveis documentadas no projeto estão:

| Variável | Uso |
|---|---|
| `CONFIG_DIR` | diretório de configuração |
| `QOBUZ_DL_PROFILE` | seleciona perfil |
| `QOBUZ_DL_IOS_HOME` | raiz opcional para caminhos relativos em fluxos iOS |
| `QOBUZ_DL_ICLOUD` | substitui o caminho detectado para o atalho `icloud:` no a-Shell |
| `QOBUZ_DL_PROXY` | proxy; a flag prevalece |
| `QOBUZ_DL_DISABLE_KEYRING` | `1` escolhe arquivo de credenciais; `0` escolhe Keyring |
| `QOBUZ_DL_LIMIT_RATE` | limite total de velocidade |
| `QOBUZ_DL_FILA_DIR` | caminho alternativo da fila |
| `QOBUZ_DL_MXM_TRADUCAO`, `QOBUZ_DL_MXM_ISRC` | desativam consultas específicas do Musixmatch quando definidos como `off` |
| `QOBUZ_DL_DISABLE_METADATA_CACHE` | `1` desliga o cache de metadados |

Há variáveis adicionais para eventos/hooks, caixas de terminal, iCloud e modo Atalho. Consulte a seção de ambiente do [README](https://github.com/kaduvercosa/qobuz-dl-ultra#-perfis-proxy-limite-de-banda-update-e-autocompletar-novo) e [`docs/EVENTOS_E_HOOKS.md`](https://github.com/kaduvercosa/qobuz-dl-ultra/blob/master/docs/EVENTOS_E_HOOKS.md).

## Credenciais

O token não deve ser guardado nem compartilhado como parte do `config.ini`. O Keyring do sistema é usado quando disponível. Se desativado ou indisponível, o token fica em `credentials.json` com permissão restrita `0600`. Proteja esse arquivo em backups, volumes e sincronizações. `qobuz-dl config` oculta credenciais; não publique a saída completa de arquivos de configuração.

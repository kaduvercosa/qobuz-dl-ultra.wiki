# Configuração

A configuração fica no `config.ini` (seção `[qobuz]`). Para ver onde ele está: `qobuz-dl config path`.

```bash
qobuz-dl config                       # mostra a configuração atual
qobuz-dl config preferencias          # menu guiado: revisa e só grava depois de confirmar
qobuz-dl config get quality           # lê uma chave
qobuz-dl config set quality 3         # grava, validando
qobuz-dl -r                           # refaz o assistente do zero
```

Ordem de prioridade: **flag na linha de comando > variável de ambiente > `config.ini` > padrão**. Um modelo comentado está em [`docs/config.example.ini`](https://github.com/kaduvercosa/qobuz-dl-ultra/blob/master/docs/config.example.ini).

## Chaves mais usadas

| Chave | Efeito |
|---|---|
| `directory` | pasta de download (aceita `~` e caminho absoluto; vazio ou `/` é recusado) |
| `quality`, `allow_quality_fallback` | qualidade pedida e se pode descer de nível |
| `folder_format`, `track_format` | modelos de nome de pasta e de arquivo |
| `save_lrc` / `no_lrc_files`, `lyrics`, `embed_lyrics` | onde gravar as letras |
| `save_cover_file`, `og_cover` | `cover.jpg` solto e capa Apple HQ |
| `multi_value_tags`, `artists_with_comma` | tags multivaloradas e nomes com vírgula |
| `no_replaygain_tag`, `no_credits_tag`, `no_album_url_tag` | desliga tags específicas |
| `musicbrainz` | grava IDs do MusicBrainz (cerca de 1 s por faixa) |
| `disable_keyring` | token em `credentials.json` (`0600`) em vez do Keyring |
| `delay`, `limit_rate`, `proxy`, `blacklist` | cuidado com a conta, banda, rede e filtro |
| `since_date`, `before_date` | filtro por data de lançamento |
| `accent_color` | cor de destaque do terminal (`R;G;B`) |

Os nomes antigos (`default_quality`, `no_fallback`, `no_lrc_files`, `no_cover`, `default_folder`...) continuam sendo lidos. Os nomes canônicos são os mesmos do tidal-dl-ultra.

## Nomes de pasta e de arquivo

Use `-ff` (pasta) e `-tf` (faixa) ou as chaves `folder_format`/`track_format`. O caractere `/` cria subpastas.

```ini
folder_format = {album_artist} - {album_title_base}{version_tag} {ExplicitFlag}
track_format  = {track_number} - {track_title} [{isrc}]
```

Pasta e arquivo aceitam conjuntos **diferentes** de variáveis. A tabela completa está em [`docs/TEMPLATES.md`](https://github.com/kaduvercosa/qobuz-dl-ultra/blob/master/docs/TEMPLATES.md).

## Várias contas (perfis)

```bash
qobuz-dl --perfil trabalho dl "<URL>"   # usa (ou cria) o perfil "trabalho"
qobuz-dl config perfis                  # lista os perfis
export QOBUZ_DL_PROFILE=trabalho        # vale para a sessão inteira
```

Cada perfil tem `config.ini`, token, bancos e fila próprios, em `perfis/NOME/`. O nome aceita letras, números, `.`, `_` e `-` (até 32).

## Proxy e limite de banda

```bash
qobuz-dl --proxy socks5://127.0.0.1:1080 dl "<URL>"   # SOCKS pede: pip install "httpx[socks]"
qobuz-dl dl --limit-rate 2M "<URL>"                   # soma de todas as faixas em paralelo
```

## Variáveis de ambiente

| Variável | Para quê |
|---|---|
| `QOBUZ_DL_PROFILE` | perfil de conta |
| `QOBUZ_DL_IOS_HOME` | pasta base no a-Shell/iOS |
| `QOBUZ_DL_PROXY` | proxy |
| `QOBUZ_DL_DISABLE_KEYRING` | `1` = token em arquivo; `0` = keyring |
| `QOBUZ_DL_LIMIT_RATE` | limite de banda |
| `QOBUZ_DL_BOX` / `QOBUZ_DL_BOX_WIDTH` | desenho e largura das caixas do terminal |
| `QOBUZ_DL_FILA_DIR` | pasta da fila do Atalho |
| `QOBUZ_DL_MXM_TRADUCAO`, `QOBUZ_DL_MXM_ISRC` | `off` desliga tradução/ISRC do Musixmatch |
| `QOBUZ_DL_DISABLE_METADATA_CACHE` | `1` desliga o cache de metadados (12 h) |
| `CONFIG_DIR` | pasta de configuração (vale nos dois programas) |

A lista completa, com as variáveis de hooks, está no [README](https://github.com/kaduvercosa/qobuz-dl-ultra#-perfis-proxy-limite-de-banda-update-e-autocompletar-novo).

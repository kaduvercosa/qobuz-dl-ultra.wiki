# Configuração

```bash
qobuz-dl -r
```

Abre o assistente interativo que cria o `config.ini`.

## O que o assistente pergunta

1. **Cor de destaque** — seletor visual; o RGB fica em `accent_color` e colore toda a interface.
2. **E-mail da conta Qobuz**.
3. **Token de autenticação do navegador** — veja a seção seguinte.
4. **Usar o keyring do sistema?** — se sim, o token é criptografado no gerenciador de credenciais do SO.
5. **Baixar e injetar letras automaticamente?**
6. **Token da API do Genius** — opcional, só se letras estiverem ligadas.
7. **Pasta de download** (padrão `Qobuz Downloads`).
8. **Formato de pasta**.
9. **Qualidade padrão** (sugere `27`).

## Por que token e não senha

A API do Qobuz **bloqueou o login por senha direta para aplicativos de terceiros**. Não há como contornar: é preciso usar um token de sessão extraído do navegador.

1. Faça login em [play.qobuz.com](https://play.qobuz.com).
2. `F12` → aba **Application** (ou **Armazenamento**) → **Local Storage** → domínio do Qobuz.
3. Encontre a entrada de usuário e copie o valor de **`token`**.
4. Cole no assistente.

O token **expira periodicamente**. Quando expirar, rode `qobuz-dl -r` de novo — ou edite `auth_token` no `config.ini` diretamente (nesse caso, `disable_keyring` precisa ser `true`, senão o valor do arquivo é ignorado em favor do keyring).

## A armadilha do keyring

Em **Linux headless, NAS e Docker**, o keyring pode falhar silenciosamente por não haver agente de credenciais. O sintoma é confuso: erro de autenticação com um token que você sabe estar correto.

Nesses ambientes:

```ini
disable_keyring = true
auth_token = seu_token_aqui
```

## Onde fica o config.ini

Ordem de precedência:

| # | Condição | Caminho |
|---|---|---|
| 1 | `QOBUZ_DL_IOS_HOME` definida | `$QOBUZ_DL_IOS_HOME/qobuz-dl/` |
| 2 | `CONFIG_DIR` definida | `$CONFIG_DIR/qobuz-dl/` |
| 3 | Windows | `%APPDATA%\qobuz-dl\` |
| 4 | iOS / a-Shell | `~/Documents/qobuz-dl/` |
| 5 | Padrão | `~/.config/qobuz-dl/` |

Na pasta ficam o `config.ini` e o banco `qobuz_dl.db`.

Use `CONFIG_DIR` para manter **perfis independentes** — cada um com configuração e banco próprios. Veja [[Receitas]].

## Conferindo

```bash
qobuz-dl -sc        # mostra a configuração atual
```

## Referência das chaves

Seção única `[qobuz]`. Tudo aqui pode ser sobreposto por flags da linha de comando.

### Conta

| Chave | Descrição |
|---|---|
| `email` | e-mail da conta |
| `password` | vazio — não é mais usado pela API |
| `auth_token` | token do navegador (vazio se estiver no keyring) |
| `user_auth_token` | token alternativo |
| `disable_keyring` | `true` guarda tokens no arquivo |
| `app_id`, `secrets` | credenciais da API, resolvidas automaticamente |

### Download

| Chave | Padrão gerado |
|---|---|
| `directory` | `Qobuz Downloads` |
| `default_quality` | `27` |
| `default_limit` | `500` |
| `folder_format` | definido no assistente |
| `fallback_folder_format` | `{album_artist} - {album_title}` |
| `track_format` | `{track_number} - {track_title}` |
| `max_workers` | `1` |
| `smart_discography` | `false` |
| `albums_only` | `false` |
| `no_fallback` | `false` |
| `no_database` | `false` |
| `no_m3u` | `false` |
| `blacklist` | `blacklist.txt` |
| `legacy_charmap` | `false` |

### Letras

| Chave | Padrão |
|---|---|
| `fetch_lyrics` | definido no assistente |
| `embed_lyrics` | `true` |
| `no_lrc_files` | `true` |
| `lyrics_translation_lang` | `pt` |
| `genius_token` | vazio ou no keyring |

### Capas

| Chave | Padrão |
|---|---|
| `embed_art` | `true` |
| `og_cover` | `true` |
| `no_cover` | `false` |
| `embedded_art_size` | `org` |
| `saved_art_size` | `org` |

### Múltiplos discos

| Chave | Padrão |
|---|---|
| `multiple_disc_prefix` | `CD` |
| `multiple_disc_one_dir` | `false` |
| `multiple_disc_track_format` | definido no código |

### Tags

Todas as chaves `no_*_tag` vêm como `false` — `no_album_artist_tag`, `no_genre_tag`, `no_replaygain_tag`, `no_isrc_tag`, `no_upc_tag`, `no_composer_tag`, e assim por diante. Há também `multi_value_tags` (`false`) e `no_credits` (`false`).

### Interface

| Chave | Exemplo |
|---|---|
| `accent_color` | `95,168,211` |

## Variáveis de ambiente

| Variável | Efeito |
|---|---|
| `CONFIG_DIR` | redireciona a pasta de configuração |
| `QOBUZ_DL_IOS_HOME` | força o diretório base no iOS |
| `NO_COLOR` | desliga cores ([no-color.org](https://no-color.org/)) |
| `FORCE_COLOR` | força cores mesmo sem terminal |
| `COLUMNS` | força a largura da interface |
| `TERM=dumb` | desliga cores |

`NO_COLOR` tem precedência sobre `FORCE_COLOR`.

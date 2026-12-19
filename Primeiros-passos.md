# Primeiros passos

## 1. Entrar na conta

```bash
qobuz-dl login            # entra pelo navegador (OAuth)
qobuz-dl login --manual   # cola o token do Web Player
qobuz-dl user             # mostra a conta
qobuz-dl logout           # apaga o login salvo neste aparelho
```

O token fica no Keyring do sistema ou, com `disable_keyring = true` (padrão no a-Shell), em `credentials.json` com permissão `0600`. Nunca compartilhe esse arquivo.

### Como obter o token manualmente

1. Abra o [Qobuz Web Player](https://play.qobuz.com) e faça login.
2. Pressione `F12` e abra **Application** (Chrome/Edge) ou **Storage** (Firefox).
3. Em **Local Storage** > `https://play.qobuz.com`, abra a chave `localuser`.
4. Copie a string `token`.
5. Rode `qobuz-dl -r` e escolha o método Auth Token.

## 2. Assistente de configuração

Na primeira vez que você baixa algo sem `config.ini`, o assistente abre sozinho. São 6 etapas: cor de destaque, login, pasta de download, qualidade, nomes de pasta/arquivo e preferências, com resumo no fim. Enter aceita o valor sugerido. Para refazer: `qobuz-dl -r`.

## 3. Primeiros downloads

```bash
qobuz-dl dl "https://play.qobuz.com/album/..."      # álbum
qobuz-dl dl "https://play.qobuz.com/artist/..."     # discografia
qobuz-dl dl "https://play.qobuz.com/playlist/..."   # playlist
qobuz-dl dl list.txt                                # lista de URLs (uma por linha)
qobuz-dl dl "URL" --dry-run                         # só simula
```

Com `list.txt`, cada lançamento concluído ganha `[DONE]` ao lado da URL. Se você interromper (`Ctrl+C`) e rodar de novo, ele pula o que já terminou.

## 4. Conferir o ambiente

```bash
qobuz-dl doctor      # diagnóstico: config, bancos, pasta de downloads (somente leitura)
qobuz-dl -h          # tela inicial com comandos e início rápido
qobuz-dl dl -h       # ajuda do comando
```

Próximo passo: [[Comandos]] e [[Configuração]].

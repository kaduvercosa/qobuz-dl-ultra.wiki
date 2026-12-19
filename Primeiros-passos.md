# Primeiros passos

## Instalar e autenticar

Instale pelo [[Instalação|guia de instalação]] e autentique a sua conta:

```bash
qobuz-dl login                    # inicia OAuth
qobuz-dl auth --oauth             # inicia OAuth explicitamente
qobuz-dl auth --oauth-no-browser  # autoriza no navegador e cola a URL de retorno
qobuz-dl login --manual           # fluxo manual com token do Web Player
qobuz-dl user                     # mostra a conta autenticada
qobuz-dl logout                   # remove a autenticação salva neste perfil
```

O fluxo OAuth pode abrir o navegador e receber o retorno local. Em servidor sem navegador, `--oauth-no-browser` pede que você cole a URL de retorno. Para o método manual, o assistente pede o token do Web Player; ele pode ser localizado no armazenamento local do site `play.qobuz.com`. O token é credencial: não o publique nem o envie em relatórios. Mais detalhes em [`docs/AUTH_OAUTH.md`](https://github.com/kaduvercosa/qobuz-dl-ultra/blob/master/docs/AUTH_OAUTH.md).

Credenciais são guardadas no Keyring quando disponível. Com `disable_keyring = true` — padrão no a-Shell — o token vai para `credentials.json`, com permissão restrita `0600`, ao lado da configuração. O token não deve ser copiado junto com `config.ini` sem considerar essa credencial separada. Veja [[Configuração]].

## Configurar a pasta e as opções

Na primeira execução, o assistente configura conta, pasta, qualidade, modelos de nomes e preferências. Para reiniciá-lo, use `qobuz-dl -r`. O caminho da configuração é mostrado por `qobuz-dl config path`; `qobuz-dl config preferencias` abre o menu guiado, e `qobuz-dl doctor` verifica ambiente, bancos e pasta.

## Baixar

```bash
qobuz-dl dl "https://play.qobuz.com/album/..."
qobuz-dl dl "https://play.qobuz.com/track/..."
qobuz-dl dl "https://play.qobuz.com/artist/..."
qobuz-dl dl "https://play.qobuz.com/playlist/..."
qobuz-dl dl lista.txt                  # uma URL por linha
qobuz-dl dl "<URL>" --dry-run          # simula sem gravar
```

O comando `dl` recebe links do Qobuz ou arquivo de URLs. Em listas processadas, as entradas concluídas são marcadas `[DONE]`; numa nova execução, as concluídas são ignoradas. O status por álbum e a recuperação de faixas estão em [[Biblioteca]].

## Fila de links

A fila pode ser alimentada por Atalhos e processada depois no terminal:

```bash
qobuz-dl fila adicionar "<URL>"
qobuz-dl fila listar
qobuz-dl fila baixar
qobuz-dl fila repetir
```

A fila é local ao perfil e à pasta de configuração. A página [[iOS e a-Shell]] explica o fluxo do Atalho e os casos em que outro processo já está usando a fila.

## Ajuda integrada

```bash
qobuz-dl -h
qobuz-dl dl -h
qobuz-dl doctor
```

A ajuda por comando reflete as opções aceitas pela versão instalada. Consulte [[Comandos]] para os grupos de comandos e opções mais usados.

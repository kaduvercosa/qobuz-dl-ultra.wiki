# Solução de Problemas

## Erro de autenticação

**Causa mais comum:** o token expirou. Isso acontece periodicamente e é normal.

```bash
qobuz-dl -r
```

**Segunda causa:** o keyring falhou. Em **Linux headless, NAS ou Docker** não há agente de credenciais, e a falha é silenciosa — você vê erro de autenticação com um token que sabe estar correto.

```ini
disable_keyring = true
auth_token = seu_token_aqui
```

Lembre: se `disable_keyring` for `false`, o valor de `auth_token` no arquivo é **ignorado** em favor do keyring. Editar o arquivo sem mudar essa chave não resolve nada.

Veja [[Configuração]] para como extrair o token do navegador.

—

## “Nada foi baixado” numa discografia

Provavelmente `—no-fallback` está ativo e nenhum álbum atende à qualidade pedida. Confirme sem gastar banda:

```bash
qobuz-dl dl <url> —dry-run
```

Nem todo álbum tem 24 bits. Pedir `-q 27` numa discografia antiga com `—no-fallback` pode legitimamente resultar em zero downloads. Veja [[Qualidade e Formatação]].

Outras causas: `—albums-only` filtrando tudo (se a discografia é só de singles), `—since`/`—before` excluindo o catálogo, ou uma blacklist agressiva demais.

—

## O programa acha que já baixou tudo

O banco tem os registros mas você não tem os arquivos — ou o contrário.

```bash
qobuz-dl —sync-db “/media/hd/musica”     # reconcilia lendo as tags do disco
qobuz-dl dl <url> —no-db                 # ignora o banco só nesta execução
```

Evite `—purge`: ele apaga o histórico inteiro. Veja [[Manutenção da Biblioteca]].

—

## Downloads falham em faixas grandes

**Se você está numa versão anterior à 2.4.8.2:** o fallback de download segmentado — acionado quando a CDN bloqueia o download direto — estava quebrado por um erro de desempacotamento que falhava na primeira linha da função. Atualize.

**Se já está atualizado:** reduza o paralelismo.

```bash
qobuz-dl dl <url> —max-workers 1 —delay 3
```

Valores altos de `—max-workers` aumentam o risco de bloqueio pela API do Qobuz.

—

## `—find-duplicates` não usa o modo acústico

Falta o `fpcalc` do Chromaprint.

```bash
sudo apt install libchromaprint-tools    # Debian/Ubuntu
brew install chromaprint                 # macOS
```

Em celular/iPad o modo por metadados é usado automaticamente e não há como mudar isso.

—

## `—verify-download` falha sempre

Falta o `ffmpeg` no `PATH`.

```bash
sudo apt install ffmpeg      # Debian/Ubuntu
brew install ffmpeg          # macOS
winget install ffmpeg        # Windows
```

Os dois são checados uma vez na inicialização, então o aviso aparece **antes** de você começar a baixar. O `fpcalc` só é cobrado se você usar `—find-duplicates`.

—

## Sem cores ao usar pipe

Isso é intencional e correto — a saída sai limpa quando não há terminal. Para forçar:

```bash
FORCE_COLOR=1 qobuz-dl stats | less -R
```

> Antes da 2.4.8.2 isso não funcionava: o `colorama.init(autoreset=True)` substituía o `sys.stdout` por um wrapper que removia as sequências ANSI, e `FORCE_COLOR` nunca tinha efeito.

Para desligar cores permanentemente, use `NO_COLOR=1` no ambiente — ela tem precedência sobre `FORCE_COLOR`.

—

## Interface quebrada ou caracteres estranhos no Windows

A degradação automática de glifos (`━`→`=`, `█`→`#`) deve resolver. Se persistir:

```bash
qobuz-dl —no-color stats
```

E prefira o **Windows Terminal**, que suporta UTF-8 e ANSI corretamente, ao `cmd.exe` legado.

—

## `unrecognized arguments: —quiet`

Você está numa versão anterior à 2.4.8.2, em que as flags de saída só funcionavam **antes** do subcomando. Como paliativo:

```bash
qobuz-dl —quiet stats      # em vez de: qobuz-dl stats —quiet
```

Atualizando, as duas ordens funcionam.

—

## `SyntaxError` ao instalar ou executar

Você está numa versão antiga de Python. A versão mínima é **3.10** (elevada de 3.9 porque o `mutagen` 1.48.0 removeu suporte a 3.9 — em 3.9 o pip instalava silenciosamente uma versão antiga do `mutagen`, nunca testada).

```bash
python3 —version
```

Versões antigas do pacote declaravam `requires-python = “>=3.6”` incorretamente, permitindo que o pip instalasse onde o código não roda.

—

## `TypeError: %d format: a real number is required, not dict`

Bug corrigido na 2.4.8.2. No Python 3.14, um `%` não escapado no texto de ajuda do argparse fazia o **programa inteiro não abrir** — nem a tela inicial. Em versões até a 3.13, o crash acontecia ao rodar `qobuz-dl import-playlist —help`.

Atualize. Se não puder, evite o Python 3.14.

—

## `import-playlist` erra muitas faixas

O `—auto` aceita correspondências com **60% ou mais** de similaridade, o que erra em faixas de nome genérico ou com muitas regravações.

Rode sem `—auto` para confirmar manualmente os casos duvidosos. Veja [[Comandos]].

Verifique também o formato do arquivo: o `.csv` precisa de colunas `artist` e `title`.

—

## `sync-playlist` apagou arquivos meus

É o comportamento documentado: o comando **espelha** a playlist, removendo localmente o que saiu dela.

Sempre rode sem `—yes` na primeira vez para revisar. Reserve o `—yes` para cron, depois de confiar no comportamento.

—

## Letras não aparecem

Verificações, em ordem:

1. `fetch_lyrics` está `true` no `config.ini`?
2. A flag `—no-lyrics` está ativa nesta execução?
3. Para retro-marcação: os arquivos têm o **ID da faixa do Qobuz** nas tags? Sem ele, o comando `lyrics` não sabe qual faixa buscar. Arquivos baixados com `—no-album-url-tag` ou tags de identificação desligadas não funcionam.
4. Algumas faixas simplesmente não têm letra em nenhuma das quatro fontes.

Veja [[Letras e Tradução]].

—

## Nomes de arquivo com caracteres estranhos

O padrão converte caracteres inválidos para equivalentes de **largura total** (`：`, `？`), o que preserva a aparência mas gera nomes fora do ASCII. Se isso incomoda na sincronização com algum dispositivo:

```ini
legacy_charmap = true
```

Isso remove os caracteres em vez de convertê-los.

—

## Formato de pasta ignorado

Provavelmente uma chave do seu `-ff` está ausente nos metadados daquele álbum, e o fallback assumiu. Defina um fallback explícito e simples:

```bash
-ff “{album_artist}/{year} - {album_title} [{barcode}]” \
-fbff “{album_artist} - {album_title}”
```

Veja [[Qualidade e Formatação]].

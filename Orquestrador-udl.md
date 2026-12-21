# Orquestrador `udl` / `ultra-dl`

Um comando só, do núcleo compartilhado `ultra-core`, que reconhece o
programa pela URL (Qobuz ou Tidal, hosts/subdomínios e prefixos) e
repassa comandos e flags para o programa certo. Ele não baixa nada por
conta própria: quem baixa continua sendo o qobuz-dl-ultra ou o
tidal-dl-ultra, com login, config e biblioteca próprios.

```bash
udl "https://play.qobuz.com/album/..."   # baixa pelo qobuz-dl-ultra
udl dl <url-qobuz> <url-tidal> --multi-tags
udl @lista.txt                           # lote misto Qobuz + Tidal
udl --simular "URL"                      # mostra o que faria, sem baixar
udl rotear <url|id|isrc>                 # só mostra para onde iria
python3 -m ultra_core                    # mesma CLI
```

Flags depois das URLs são do programa do link e vão repassadas sem
interpretação. Flags do orquestrador: `--em qobuz|tidal|ambos`,
`--simular` e `--perfil NOME` antes do comando; depois de `--`, tudo é
do programa. Repasse fiel também vale nomeando o programa:
`udl qobuz config show`, `udl tidal doctor`.

## Busca perguntando a plataforma (`search`/`comparar`)

```bash
udl search artista álbum     # pergunta Qobuz, Tidal ou Ambos
udl comparar artista álbum   # mesma busca nos dois
```

É o atalho para procurar o mesmo lançamento no Qobuz e no Tidal sem
abrir os dois programas; para buscar e baixar só no Qobuz, continua
valendo o `qobuz-dl search` interativo (veja [[Comandos]]). Dedup entre
catálogos por ISRC, comparação de qualidade real antes de baixar e
histórico unificado estão anotados como próximos passos, ainda não
implementados.

## Home do `udl`

Sem argumentos ou com `--help`/`-h`, o `udl` abre a mesma tela inicial
dos programas irmãos: **logo em bloco `ULTRA`/`CORE` em destaque**
(`accent_color`), a **versão do ultra-core em cinza logo abaixo**,
`Uso:`, início rápido (`udl dl <url>`, `udl doctor`, `udl rotear <url>`,
`udl search <termo>`), comandos, flags globais e dicas com o estado dos
dois programas (instalado/não instalado). Só comandos e rótulos antes
de `:` levam a cor de destaque; sem cor/TTY não sai ANSI. Em terminal
estreito os painéis quebram dentro da largura e, abaixo de 40 colunas,
o logo degrada para o texto `ULTRA-CORE`. Nos comandos próprios do
orquestrador (`rotear`, `doctor`, `config`, `fila`, `completion`,
`update`), `-h`/`--help` também abre a home em vez de executar a ação —
pedir ajuda nunca apaga a fila. Mesmo desenho da home do qobuz: veja
[[Home-e-terminal]].

## Roteamento, fila e configuração

Só o inequívoco vai sozinho: URL `qobuz.com`/`play.`/`open.`/`www.` vai
para o qobuz-dl-ultra e `tidal.com`/`listen.`/`www.` para o
tidal-dl-ultra; `qobuz:<id>`/`tidal:<id>` vai pelo prefixo. ISRC e ID
pelado existem nos dois catálogos: o `udl` pede `--em` ou a preferência
do config, sem chutar.

```bash
udl fila adicionar <url> [url...] [flags]
udl fila listar
udl fila rodar        # item que falha continua na fila
udl fila remover 2
udl fila limpar
udl doctor            # diagnóstico dos dois programas
udl config show
udl config set isrc_padrao tidal
```

A configuração própria fica em `Documents/.ultra-dl/config.ini` no
iOS/a-Shell e `~/.config/ultra-dl/config.ini` fora dele — só
preferências de roteamento (`accent_color`, `programa_padrao`,
`isrc_padrao`, `id_padrao`, `executavel_qobuz`, `executavel_tidal`,
`flags_qobuz`, `flags_tidal`), nunca credencial. Se o programa da URL
não estiver instalado, o `udl` avisa com a instrução de instalação do
seu dispositivo (iOS/a-Shell, Termux, Windows, macOS, Linux) sem
bloquear o outro programa; programa instalado mas quebrado vira aviso
claro, sem traceback. Num lote misto, o grupo instalado baixa e só o
grupo ausente falha, com o aviso.

> Estado: o orquestrador (incluindo home com logo e `udl search`) está
> mergeado no `ultra-core` mas **ainda não publicado** — por enquanto só
> aparece com o núcleo instalado em modo editável. Quando publicar,
> esta página passa a valer para a instalação comum
> (`pip install -U ultra-core qobuz-dl-ultra tidal-dl-ultra`). Estado
> geral master × PyPI: [[Estado-master-e-PyPI]].

# Cross-platform: Windows, macOS, Linux, iOS/a-Shell e Termux

> Estado: fatia **publicada na 2.7.12** (PyPI e release `v2.7.12`,
> 2026-12-22; núcleo `ultra-core` atual 0.9.4). As tags `v2.7.10` e
> `v2.7.11` foram queimadas sem PyPI. Instalação por aparelho em
> [[Instalação-por-dispositivo]]; estado master × PyPI em
> [[Estado-master-e-PyPI]]; problemas de caminho no Windows em
> [[Solução-de-problemas]].

Adoção da fatia cross-platform do núcleo (`ultra_core.plataforma`,
PR #34 do ultra-core). O pin continua `ultra-core>=0.9.1,<0.10`,
sem subir o piso: `qobuz_dl/auxiliares/plataforma.py` é uma **ponte
de compatibilidade** que delega ao núcleo quando ele tem as
primitivas e usa reserva local equivalente com um núcleo anterior à
fatia, sem mudar chamador.

## O que vale em todo sistema

- **Orçamento de caminho:** componente em 255 **bytes** UTF-8 e, no
  Windows, caminho **total** em 260 caracteres (trunca o relativo mais
  longo, extensão preservada; base longa demais é erro claro, nunca
  baixar em outra pasta). Colisão case-insensitive/NFC-NFD
  (`Álbum` x `álbum`) ganha sufixo ` (2)` em vez de misturar álbuns.
- **Terminal:** UTF-8 com `errors="replace"` e VT no Windows na
  partida (CMD em cp1252 não derruba acento/emoji; cor e OSC 8
  funcionam). Links OSC 8 delegam ao `hiperlink` do núcleo quando
  presente; o painel segmentado dentro do retângulo continua o desenho
  aprovado, sem mudança visual.
- **SIGTERM:** mesma limpeza do Ctrl+C, código de saída 143
  (Ctrl+C continua 130).
- **Notificação opt-in:** `dl --notificar` ou `notificar = true` no
  config.ini (padrão desligada). Termux:API, `osascript`,
  `notify-send` ou toast do PowerShell, best-effort.
- **`dl --abrir-pasta`:** abre a pasta de downloads no Explorer,
  Finder ou `xdg-open` ao terminar (no iOS/a-Shell não há rota e o
  programa só avisa o caminho).

## PowerShell e hooks

```powershell
qobuz-dl completion powershell | Out-String | Invoke-Expression  # no $PROFILE
```

`qobuz-dl hooks exemplos` mostra hooks para PowerShell, CMD, bash/zsh
e Termux. Os dados vão por variáveis `QOBUZ_DL_*` (ex.:
`QOBUZ_DL_PASTA`), nunca interpolados na linha de comando.

## Termux (Android)

```sh
pkg install python ffmpeg
termux-setup-storage
pip install -U qobuz-dl-ultra
```

Sem pasta configurada, o destino padrão é
`~/storage/shared/Download/Qobuz Downloads` quando o
`termux-setup-storage` já rodou (visível nos outros apps), senão
`~/Downloads` dentro do app. Keyring costuma não existir no Termux:
use `disable_keyring = true` no config.ini (o login fica em
`credentials.json` 0600). Simulação em teste cobre detecção/destino;
aparelho real continua pendente de validação.

## Doctor, backup e favoritos

- `qobuz-dl doctor [--json]` mostra também dispositivo, destino
  padrão, terminal (encoding/TTY/VT/`NO_COLOR`), estado do Termux e a
  versão do ultra-core (e se a plataforma veio do núcleo ou da ponte).
- `qobuz-dl config backup [destino]`: backup do config.ini com
  segredos redigidos (`<redacted>`), arquivo privado, sem sobrescrever
  backup anterior.
- `qobuz-dl library exportar-favoritos [arquivo.json]`: exporta os
  favoritos do catálogo local em JSON (id, artista, título, estado,
  qualidade real registrada e URL), sem rede e sem sobrescrever
  arquivo existente. Com `--json` e sem arquivo, imprime no stdout.

## CI Windows/macOS/arm64/canário (colável)

O app do GitHub não grava `.github/workflows/`. Os arquivos prontos
para colar estão em `docs/ci-colavel/` (e na cópia entregue ao dono):

| Arquivo | Destino | O que muda |
| :--- | :--- | :--- |
| `tests.yml` | `.github/workflows/tests.yml` | Ubuntu 3.10–3.15 + Windows 3.10/3.13 em PR/push; macOS 3.10/3.13 só semanal/manual; ffmpeg/áudio real só no Ubuntu/Python 3.12; `-ra --tb=short` |
| `arm64-semanal.yml` | `.github/workflows/arm64-semanal.yml` (novo) | Testes semanais em `ubuntu-24.04-arm` / Python 3.13 |
| `canary.yaml` | `.github/workflows/canary.yaml` | Falha abre/reusa issue automática; e-mail vira `continue-on-error` |

Estado em 2026-12-22: o `tests.yml` com Windows/macOS **já está ativo**
e o **ffmpeg já roda só em 1 job** (Ubuntu/Python 3.12, com
`QOBUZ_REQUIRE_REAL_TOOLS=1` só nele; nos demais, testes de áudio real
pulados). O `pip-audit` ignora só a CVE-2026-137940 do Pillow, sem
correção publicada. Foi esse CI que
expôs o exit 15 do Windows (`os.kill(SIGTERM)` no teste de sinais mata
o processo no Windows, onde não há sinal de verdade) e as falhas de
separador de caminho; as correções entraram no PR #84 (mergeado em
2026-12-22, CI Windows/macOS verde) junto com as correções de caminho
do Windows resumidas abaixo, e a normalização de `get_track_url` em
todos os caminhos entrou no PR #83 (mergeado no mesmo dia). A matriz
ativa em PR/push é Ubuntu Python 3.10–3.15 e Windows 3.10/3.13;
macOS 3.10/3.13 roda só no schedule semanal e no
`workflow_dispatch` manual (decisão de 2026-12-22: a fila macOS
arm64 escassa cancelava job sem runner em ~15 min; em PR/push os
jobs macOS são pulados).
`arm64-semanal.yml` e o `canary.yaml` melhorado (issue automática +
e-mail `continue-on-error`) já estão em `.github/workflows/`. O estado
de cada modelo colável está em `docs/ci-colavel/README.md`. Pendência
honesta: os **secrets de e-mail do CI estão inválidos** — o alerta por
e-mail não chega até o dono corrigi-los; confira a aba Actions. Veja
[[Canário-e-CI]].


## Windows: caminhos, iCloud e arquivo em uso

- A pasta resolvida nunca é devolvida com o prefixo estendido `\\?\`: ele é detalhe de chamada ao Win32, não identidade da pasta. Prefixo já gravado é normalizado na leitura e UNC continua `\\servidor\share\...`.
- Fora de iOS/macOS, candidatos iCloud do a-Shell não são fingidos: no Windows/Linux, `icloud:` só resolve com `QOBUZ_DL_ICLOUD` apontando para uma pasta existente.
- Substituição/renomeação/remoção atômicas repetem sob WinError 5/32/33 (leitor, antivírus ou outro comando segurando o arquivo), incluindo fila, journals, config e credenciais.
- A imagem Docker inclui `/setup/iniciar.py` e o usa como entrypoint; o compose monta o mesmo caminho.

## Extras opcionais e ponte de utilidades (a partir da 2.7.12)

- `cryptography` e `keyring` são extras opcionais (`crypto` e
  `keyring`, os dois no `all`), igual ao tidal-dl-ultra: sem `crypto`
  o resto baixa normal e só a sessão/download segmentado cifrado pede
  `pip install "qobuz-dl-ultra[crypto]"`; sem `keyring` o login fica
  em `credentials.json` 0600, com aviso. No a-Shell o cryptography já
  vem instalado e é usado como está (sem piso de versão).
- O núcleo traz `httpx[http2,socks]`: proxy `socks5://` funciona sem
  instalar nada a mais.
- aiolimiter/filelock/wcwidth chegam pela ponte
  `qobuz_dl/auxiliares/utilidades.py`: primitiva do ultra-core quando
  presente, pacote avulso quando instalado, ou reserva
  local equivalente -- sem apertar o pin do núcleo.

## Fila única e Python futuro (master, ainda não lançado)

Na `master` (ainda não no PyPI), a fila do Atalho é única e
compartilhada entre Qobuz, Tidal e `udl`
(`<config ultra-dl>/fila`; no iOS/a-Shell,
`Documents/.ultra-dl/fila`; `ULTRA_DL_FILA_DIR` muda o lugar para os
três, variáveis antigas no mesmo lugar): qualquer porta aceita link
dos dois serviços (`qobuz-dl adicionar "LINK"` é alias exato de
`fila adicionar`; `--simular` não grava nem consulta o nome e flags
depois do link ficam guardadas no item), quem baixa delega o link do
outro programa ao dono e o perfil fica gravado no item. Detalhes em
[[Fila-única]] e em `docs/IOS_ATALHO.md` do repositório.

Subprocesso textual decodifica UTF-8 explicitamente e o ambiente
delegado pede `PYTHONIOENCODING=utf-8`, para o Windows em cp1252 e o
Python 3.15 (UTF-8 padrão) se comportarem igual. O canário de Python
futuro (`tests-python-novo.yml`, semanal/manual, sem pesar PR) prova
3.15t free-threaded e 3.16-dev; thread de fundo não herda
`contextvars` no free-threaded. Suporte declarado continua
3.10–3.15 — ver [[Python-3.10-a-3.15]].

## Aviso de demora (master, não lançado; PyPI 2.7.12)

Nenhuma espera fica muda: linha viva aos 5 s, espera conhecida de 4 s
ou mais imediata com contagem, permanente aos 30 s e no máximo uma
por minuto, resumo final e aviso agregado no paralelo, com
`sem dados há Xs` na barra. Sem thread nova em nenhuma plataforma
(a-Shell incluso): tarefa do laço principal no caminho assíncrono e
dormidas em fatias de até 1 s no síncrono. Tela estreita (< 60
colunas, iPhone) abrevia numa linha física; não-TTY/pipe só recebe
permanentes sem ANSI; `NO_COLOR`/`--no-color` sem cor; sem Unicode,
ASCII; JSON só com evento em stderr; `--quiet` cala até 60 s; no
Atalho só o batimento de 32 caracteres. Nunca token/URL com código.
Detalhe em [[Home-e-terminal]].

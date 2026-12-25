# Solução de problemas

Primeiro passo em qualquer aparelho: `qobuz-dl doctor` (diagnóstico de
ambiente, config, bancos, keyring, pasta e sentinelas; não altera nada
sem `--fix`, que aplica só correções seguras como permissão do
`config.ini` e criação da pasta de downloads; `--json` para scripts). Ao pedir ajuda, **nunca cole token, cookie ou URL
de retorno do OAuth** em chat/issue/print: só o comando, a mensagem de
erro e nomes de campos, sem query.

## Login e conta

| Sintoma | O que fazer |
| :--- | :--- |
| "Você não está logado." | `qobuz-dl login` (OAuth) — veja [[Login-e-conta]] |
| `401 Unauthorized` | Token inválido/expirado: `qobuz-dl login` de novo; no Docker, `docker compose run --rm qobuz-dl -r` |
| OAuth sem URL para copiar (só "conexão realizada") | Aba anônima/privada, sem sessão do Qobuz; o erro de conexão em `localhost:11111` é esperado, copie essa URL |
| Config copiado de outra máquina "sem o token" | O token estava no keyring da outra máquina: refaça o login (`-r` no Docker) |
| Headless/NAS/WSL sem keyring | `disable_keyring = true`: token em `credentials.json` (0600), nunca no `config.ini` |

## Pasta de download

- **a-Shell trocou de container** (reinstalar/atualizar o app): o
  `directory` com UUID antigo é regravado uma vez como `~/Documents/...`,
  preservando comentários e ordem, e o aviso some. `~/...` e caminho do
  container sem `/Documents` resolvem para dentro de `~/Documents`.
  Destino externo realmente indisponível (iCloud/Arquivos) é preservado
  sem regravar; `--dry-run`/consultas não gravam nada. `doctor --fix`
  também aplica. Veja [[Configuração]].
- **Destino inacessível na hora de baixar**: usa o default canônico só na
  operação atual (no iOS, normalmente `~/Documents/Qobuz Downloads`),
  avisando causa e caminho efetivo, sem alterar o `config.ini`. Se nem o
  default servir, para com mensagem explícita em vez de gravar em outro
  lugar.
- **`directory` vazio ou `/`**: recusado com erro claro.
- **Disco cheio no meio do álbum** (`ENOSPC`): a faixa para com o erro,
  sem trocar de pasta nem baixar a qualidade; libere espaço e rode o
  mesmo comando — retoma pelas faixas concluídas, e parcial não vira
  faixa concluída (`.part` só é promovido após conferir tamanho/HTTP).
- **Docker: arquivos não aparecem em `musicas`** / `Sem permissão para
  gravar`: use sempre o Compose do projeto e confira com
  `docker compose run --rm qobuz-dl doctor`; dentro do container a pasta
  é `/home/qobuz/QobuzDownloads`. `O assistente precisa de um terminal`:
  rode uma vez sem `-T`/agendador. `docker: command not found` /
  `Cannot connect to the Docker daemon`: Docker não instalado ou parado.

- **Arquivo `.part` ou pasta incompleta**: repita o mesmo download — pasta
  e relatório retomam as faixas pendentes. Para limpar temporários
  abandonados, confira `qobuz-dl cleanup` antes de usar `--apagar`.
- **Arquivos não aparecem no iCloud**: confira o caminho efetivo do aviso
  — se o destino `icloud:` estava indisponível, o download foi para
  `Documents` naquela operação. O programa não controla a sincronização
  nem força o download local; isso depende do iOS, da rede e do espaço.
  `QOBUZ_DL_ICLOUD` precisa apontar para uma pasta iCloud existente.
- **Destino escolhido e fallback indisponíveis**: os dois caminhos são
  criados e testados; se nenhum servir, o erro explícito informa as
  causas — corrija permissões, montagem ou disponibilidade e tente de
  novo. Confira `directory` com `qobuz-dl config get directory`.
- **Docker/SELinux**: `permission denied` em Fedora/RHEL/CentOS pode pedir
  o rótulo `:z` na montagem do volume (veja
  [[Instalação-por-dispositivo]]).

## Rede, ritmo e qualidade

- **429 / limite do servidor**: baixe `max_workers`, ligue
  `adaptive_workers` ou use `limit_rate`/`--limit-rate`; o ritmo de API
  padrão é `requests_per_minute = 480`. Veja
  [[Desempenho-e-paralelismo]].
- **`NO_PROXY` malformado** (ex.: `NO_PROXY=[::1]`): não derruba mais o
  programa — a criação do cliente repete sem `trust_env` (conexão direta)
  só nesse caso. Proxy: `--proxy` > `QOBUZ_DL_PROXY` > `proxy` no config >
  `HTTPS_PROXY`; `socks5://` funciona sem instalar nada a mais.
- **Qualidade menor que a pedida**: é o conteúdo real ou fallback — veja
  [[Qualidade-real]]; `--no-fallback` pula em vez de descer.
- **Faixas faltando/falhadas**: `qobuz-dl retry` repete as puladas/falhas
  dos álbuns já baixados (usa o `.report.json` de cada álbum).
- **Parece travado, sem dizer o motivo** (publicado no PyPI (2.8.1 atual);
  na 2.8.1 do PyPI já há): o aviso de demora mostra linha viva
  aos 5 s e permanente `[!]` aos 30 s com operação, serviço, item,
  decorrido, tentativa e motivo — se nada aparece em 30 s, confira se
  não está com `--quiet` (cala até 60 s) ou `QOBUZ_DL_DEMORA=off`.
  Veja [[Home-e-terminal]].

## Fila e Atalhos (iOS)

Se `qobuz-dl` não estiver no `PATH` do a-Shell, use
`python3 -m qobuz_dl ...`. Long Command interrompido à força pode deixar a
marca de execução ativa por um intervalo: espere cerca de 30 segundos ou
encerre o a-Shell e tente de novo. A fila recusa um segundo consumidor
enquanto outra execução a processa; link que falhou: `qobuz-dl fila
listar` e `qobuz-dl fila repetir` (na publicado no PyPI (2.8.1 atual),
`qobuz-dl fila retry` baixa de novo só o que faltou/falhou — ver
[[Fila-única]]). Na master, o resultado devolvido pelo Long Command é
só o resumo total da fila, sem barra/aviso/log intermediário: progresso
ao vivo é o banner, não o texto final. O banner do Execute Long Command
precisa do comando `progress` do a-Shell e do app em primeiro plano —
fluxo completo em [[Instalação-por-dispositivo]].

## Windows (2.7.12 publicada)

- **Caminho com `\\?\` ou separador misto**: corrigido na 2.7.12 — a
  pasta resolvida nunca é devolvida com o prefixo estendido, subpasta
  digitada com `/` não gera separador misto e caminho com raiz sem
  drive (`/externa/Musica`) não é tratado como relativo. Se ainda
  aparecer, confira se a instalação é mesmo a 2.7.12
  (`qobuz-dl --version`) e atualize com
  `pip install -U ultra-core qobuz-dl-ultra`.
- **Arquivo em uso (WinError 5/32/33)**: escritas atômicas, fila e
  journals repetem a operação em vez de falhar na hora
  (leitor/antivírus segurando o arquivo).
- **Caminho total longo demais**: orçamento de 260 caracteres no
  Windows e 255 bytes por componente; base longa demais é erro claro,
  nunca download em outra pasta — encurte a pasta base.

## Instalação e extras

- **a-Shell**: não instale os extras de recursos; use o que já vem
  instalado (Pillow incluso) e confira com `doctor`. Atualize o núcleo
  junto: `pip install -U ultra-core qobuz-dl-ultra`.
- **`ffmpeg`/`ffprobe`/`fpcalc` ausentes**: são programas do sistema, não
  vêm pelo pip (verificação de integridade e fingerprint dependem deles).
- **`accent_color` inválida**: não bloqueia nada (nem o login); vale a cor
  padrão, com aviso no início e WARN no `doctor`. Nome de cor ou `R;G;B`
  valem — veja [[Configuração]].
- **Sessão/download segmentado cifrado pede `cryptography`**: desde a
  2.7.12 ele é extra opcional — `pip install "qobuz-dl-ultra[crypto]"`;
  sem ele o resto baixa normal. Sem o extra `keyring`, o login fica em
  `credentials.json` 0600, com aviso (não é erro).
- **Recurso novo não aparece no `pip install`**: confira a versão
  instalada e o estado master × PyPI em [[Estado-master-e-PyPI]]; as
  tags `v2.7.10`/`v2.7.11` foram queimadas sem PyPI, a publicada é a
  2.7.12.

## Códigos de saída

`0` deu certo · `1` falhou no todo ou em parte · `2` uso errado (ação
desconhecida/argumento que falta) · `130` Ctrl+C ·
`143` SIGTERM.

## Relatar um problema

Inclua versão (`qobuz-dl --version`), sistema, o comando sem segredos e a
saída relevante de `qobuz-dl doctor`, numa
[issue no repositório](https://github.com/kaduvercosa/qobuz-dl-ultra/issues).
Remova tokens, senhas, URLs assinadas/de retorno e dados pessoais dos
registros — só método, caminho sem query e nomes de campos.

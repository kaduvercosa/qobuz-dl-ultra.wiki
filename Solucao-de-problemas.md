# Solução de problemas

Primeiro passo em qualquer aparelho: `qobuz-dl doctor` (diagnóstico de
ambiente, config, bancos e sentinelas; `--fix` corrige o seguro,
`--json` para scripts). Ao pedir ajuda, **nunca cole token, cookie ou URL
de retorno do OAuth** em chat/issue/print: só o comando, a mensagem de
erro e nomes de campos, sem query.

## Login e conta

| Sintoma | O que fazer |
| :--- | :--- |
| "Você não está logado." | `qobuz-dl login` (OAuth) — veja [[Login-e-conta]] |
| `401 Unauthorized` | Token inválido/expirado: `qobuz-dl login` de novo; no Docker, `docker compose run --rm qobuz-dl -r` |
| OAuth sem URL para copiar (só "conexão realizada") | Aba anônima/privada, sem sessão do Qobuz; o erro de conexão em `localhost:11111` é esperado, copie essa URL |
| Config copiado de outra máquina "sem o token" | O token estava no keyring da outra máquina: refaça o login (`-r` no Docker) |
| Headless/NAS sem keyring | `disable_keyring = true`: token em `credentials.json` (0600), nunca no `config.ini` |

## Pasta de download

- **a-Shell trocou de container** (reinstalar/atualizar o app): o
  `directory` com UUID antigo é regravado uma vez como `~/Documents/...`,
  preservando comentários e ordem, e o aviso some. `~/...` e caminho do
  container sem `/Documents` resolvem para dentro de `~/Documents`.
  Destino externo realmente indisponível (iCloud/Arquivos) é preservado
  sem regravar; `--dry-run`/consultas não gravam nada. `doctor --fix`
  também aplica. Veja [[Configuracao]].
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

## Rede, ritmo e qualidade

- **429 / limite do servidor**: baixe `max_workers`, ligue
  `adaptive_workers` ou use `limit_rate`/`--limit-rate`; o ritmo de API
  padrão é `requests_per_minute = 480`. Veja
  [[Desempenho-e-paralelismo]].
- **`NO_PROXY` malformado** (ex.: `NO_PROXY=[::1]`): não derruba mais o
  programa — a criação do cliente repete sem `trust_env` (conexão direta)
  só nesse caso. Proxy: `--proxy` > `QOBUZ_DL_PROXY` > `proxy` no config >
  `HTTPS_PROXY`; `socks5://` exige `pip install httpx[socks]`.
- **Qualidade menor que a pedida**: é o conteúdo real ou fallback — veja
  [[Qualidade-real]]; `--no-fallback` pula em vez de descer.
- **Faixas faltando/falhadas**: `qobuz-dl retry` repete as puladas/falhas
  dos álbuns já baixados (usa o `.report.json` de cada álbum).

## Instalação e extras

- **a-Shell**: não instale os extras de recursos; use o que já vem
  instalado (Pillow incluso) e confira com `doctor`. Atualize o núcleo
  junto: `pip install -U ultra-core qobuz-dl-ultra`.
- **`ffmpeg`/`ffprobe`/`fpcalc` ausentes**: são programas do sistema, não
  vêm pelo pip (verificação de integridade e fingerprint dependem deles).
- **`accent_color` inválida**: não bloqueia nada (nem o login); vale a cor
  padrão, com aviso no início e WARN no `doctor`. Nome de cor ou `R;G;B`
  valem — veja [[Configuracao]].
- **Recurso da master não aparece no `pip install`**: a master acumula
  melhorias ainda não publicadas — veja [[Estado-master-e-PyPI]].

## Códigos de saída

`0` deu certo · `1` falhou no todo ou em parte · `2` uso errado (ação
desconhecida/argumento que falta) · `130` Ctrl+C.

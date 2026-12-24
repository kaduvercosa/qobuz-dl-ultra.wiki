# Estado: master × PyPI

> Conferido em 2026-12-24 contra a branch `master` do GitHub
> (`kaduvercosa/qobuz-dl-ultra`, `__version__ = "2.7.12"`, head
> `37c123a`) e o PyPI (2.7.12).
> Esta página envelhece: em divergência, valem o `CHANGELOG.md` do
> repositório e a página do pacote no PyPI.

## Publicado (o que o `pip install` entrega)

- **qobuz-dl-ultra 2.7.12** no PyPI, com release `v2.7.12` no GitHub
  (seção datada de 2026-12-22 no `CHANGELOG.md`). É a instalação
  recomendada em todos os dispositivos — veja
  [[Instalação-por-dispositivo]].
- O núcleo compartilhado publicado é o **ultra-core 0.9.4**
  (pin `ultra-core>=0.9.1,<0.10`, sem subir o piso: núcleo anterior
  dentro da faixa degrada sem erro e o recurso que só o núcleo novo
  tem simplesmente não age até atualizar).
- O orquestrador `udl`/`ultra-dl` está **publicado** no ultra-core —
  veja [[Orquestrador-udl]].
- As tags `v2.7.10` e `v2.7.11` foram **queimadas sem publicação** no
  PyPI (a fatia cross-platform, anunciada para a 2.7.10, entrou na
  2.7.12). Não há o que instalar dessas versões.

## O que a 2.7.12 traz

- **Cross-platform** (adoção da fatia do núcleo, PR #34 do ultra-core,
  com ponte de compatibilidade e reserva local): orçamento de caminho
  total no Windows (260) e componente em 255 bytes, colisão
  case-insensitive/NFC-NFD com sufixo ` (2)`, terminal UTF-8 + VT no
  Windows, SIGTERM com a mesma limpeza do Ctrl+C (código 143),
  notificação de fim de download só opt-in (`dl --notificar` ou
  `notificar = true`, padrão desligada), `dl --abrir-pasta`,
  `completion powershell`/`pwsh`, `hooks exemplos`, Termux detectado
  com destino padrão em `~/storage/shared/Download/Qobuz Downloads`,
  `doctor` expandido, `config backup` sem segredos e
  `library exportar-favoritos` em JSON. Detalhes em
  [[Cross-platform]].
- **Tradução automática opt-in:** `lyrics_auto_translation = false` por
  padrão (flag `--lyrics-auto-translation`, assistente perguntando).
  Ligada, usa o Google Tradutor web não oficial — as linhas da letra
  são enviadas ao Google — e só entra quando nenhuma fonte traz
  tradução humana; o `COMMENT` marca `tradução automática`. Tradução
  humana de qualquer provedor sempre vence. Veja
  [[Biblioteca-e-templates]].
- **Pasta só com o artista principal:** `{album_artist}` e `{artist}`
  do `folder_format` mostram só o 1º artista principal, no álbum, na
  faixa avulsa, na playlist como álbuns e no `organize` retroativo
  (que reorganiza as pastas existentes; `organize --dry-run` mostra
  antes). Compilação continua `Various Artists` e nome com vírgula
  (Tyler, The Creator) fica intacto. Tags, créditos, relatório e nome
  do arquivo seguem com todos os artistas. Álbum homônimo de outro ID
  não se mistura: ganha pasta com sufixo de ID (ex.:
  `Ao Vivo [123] [FLAC 24/96]/`).
- **`cryptography` e `keyring` opcionais:** extras `crypto` e `keyring`
  (os dois no `all`), com degradação elegante — sem `crypto` o resto
  baixa normal e só a sessão/download segmentado cifrado pede
  `pip install "qobuz-dl-ultra[crypto]"`; sem `keyring` o login mora em
  `credentials.json` 0600, com aviso. Proxy `socks5://` funciona sem
  instalar nada a mais (`httpx[http2,socks]` no núcleo).
- **Correções do Windows real e do núcleo novo:** prefixo estendido
  `\\?\` fora da identidade da pasta, separadores mistos, arquivo em
  uso (WinError 5/32/33), raiz sem drive, compatibilidade com o
  ultra-core 0.9.3+ e normalização de `get_track_url` em todos os
  caminhos (`bit_depth`/taxa em kHz; taxa estranha vira desconhecida,
  nunca qualidade falsa — veja [[Qualidade-real]]).
- **Já vinha das versões anteriores e continua:** pool com
  backpressure e desempenho paralelo, capa reutilizada por álbum com
  aviso único, `inspect` com painel `COMMENT` destrinchado e links
  segmentados OSC 8 dentro do retângulo, home com logo em
  `accent_color` e versão em cinza logo abaixo, qualidade real do
  conteúdo em tudo e autocorreção da pasta de container iOS antigo.

## Master depois da 2.7.12

A `master` segue declarando `2.7.12`, mas já acumula código novo na
seção **Não lançado** do `CHANGELOG.md` — **nada disto está no
PyPI**: quem instala recebe a 2.7.12 acima:

- **Fila única compartilhada** `udl`/Qobuz/Tidal (mesma fila em
  qualquer porta, perfil gravado no item, migração das filas
  antigas), porta top-level `qobuz-dl adicionar` (= `fila
  adicionar`, confirma com o nome), **`retry` baixando de fato só o
  que faltou/falhou** nas três portas e **Atalho em telas de até 32
  caracteres** (texto puro, nome em vez de só ID, parcial como
  estado próprio) — ver [[Fila-única]].
- **COMMENT com categorias e endereço fixo** (01 ORIGEM … 08 NOTAS;
  cabeçalho só no painel, slot vazio colapsa, nota sempre na 08;
  `tags` retroativo força a ordem canônica mesmo só reordenando).
- **`organize`** levando arquivos relacionados à faixa/álbum e
  removendo a pasta esvaziada pela execução (desconhecido/lixo de SO
  fica e avisa), com `--dry-run`/journal/`--undo`.
- **Desempenho** do `organize` e dos outros modos (journal
  append-only, cache por álbum, um parse por faixa, inventário
  único; benchmark sintético do `organize` de >300 s para ~1,3 s).
- **Correções:** `inspect` com numpy incompatível degrada a análise
  espectral com motivo em pt-BR sem derrubar o relatório; nome do
  conteúdo ao adicionar por qualquer porta; subprocesso textual em
  UTF-8 explícito (Windows cp1252) e canário de Python futuro
  (3.15t free-threaded/3.16-dev, semanal/manual).
- **CI:** o workflow de changelog publica o resultado também como
  artifact `changelog-<tag>` (`changelog.md` integral) para a
  próxima release; prova real só na próxima tag.

Publicação (tag, release, PyPI) é decisão separada do merge; quando
sair versão nova, as notas da release são as do changelog automático
do GitHub, sem descrição manual, e o workflow confere tag ×
`__version__` antes de publicar. Ao publicar, esta página deve ser
refeita na mesma fatia.

## Pendências honestas

- **Secrets de e-mail do CI inválidos:** o alerta por e-mail dos
  workflows não chega enquanto os secrets de SMTP do repositório não
  forem corrigidos pelo dono; confira sempre a aba Actions (ausência
  de e-mail não prova que passou) — veja [[Canário-e-CI]].
- **Validação em conta/aparelho real:** conta Qobuz real, iPhone/a-Shell
  e Windows/macOS/Termux reais continuam sendo validação manual; o CI
  cobre Windows 3.10/3.13 em PR/push e macOS 3.10/3.13 só semanal/
  manual, mas CI verde não é aparelho real.

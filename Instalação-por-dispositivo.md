# Instalação por dispositivo

Requisito: assinatura ativa do Qobuz e Python 3.10–3.15 (exceto Docker,
que já traz tudo). Depois de instalar, rode `qobuz-dl` uma vez: o
assistente de 6 etapas abre sozinho (veja [[Configuração]] e
[[Login-e-conta]]). `qobuz-dl doctor` mostra o que está disponível no seu
aparelho; `qobuz-dl update --check` confere se há versão nova. Publicado
hoje no PyPI: **2.8.3** (2026-12-25; núcleo `ultra-core` atual 0.10.6)
— veja [[Estado-master-e-PyPI]].

## Windows, macOS e Linux (PyPI, recomendado)

Com Python 3.10–3.15 instalado, no terminal (PowerShell/Terminal):

```bash
pip install qobuz-dl-ultra
qobuz-dl
```

Atualizar: `pip install -U ultra-core qobuz-dl-ultra` (o núcleo anda
junto; no a-Shell, idem). A fatia cross-platform (orçamento de caminho
do Windows, `dl --abrir-pasta`, `completion powershell`, Termux com
destino padrão em `~/storage/shared/Download/Qobuz Downloads` etc.)
está publicada desde a 2.7.12 (2.8.3 atual) — veja [[Cross-platform]]; aparelho
Windows/macOS/Termux real continua sendo validação manual. Também roda como `qdl` ou `python -m qobuz_dl`
de qualquer pasta (no a-Shell, `python3 -m qobuz_dl` se `qobuz-dl` não
estiver no `PATH`).

`qobuz-dl update` verifica o PyPI e pede confirmação quando aplicável;
`qobuz-dl update --check` só verifica e retorna código `10` se houver
versão nova. No Docker, no a-Shell e na instalação por código-fonte,
`update` informa como atualizar em vez de substituir o ambiente (Docker:
`docker compose pull`).

## iPhone/iPad — a-Shell

```bash
pip install qobuz-dl-ultra
qobuz-dl
```

- **Não instale os extras de recursos no a-Shell**: use o que já vem
  instalado (Pillow incluso); `qobuz-dl doctor` confere. Só para rodar os
  testes do projeto é que entra o `requirements-dev.txt` do repositório
  (e o `requirements-ashell.txt`/`constraints-ashell.txt` são exclusivos
  do a-Shell — nunca use no Linux/Docker/CI).
- Limites da [documentação oficial do a-Shell](https://github.com/holzschu/a-shell),
  que o programa respeita: o `pip` do a-Shell **só instala pacote Python
  puro** (o compilador C de lá não gera biblioteca dinâmica que o Python
  carregue — por isso nada de dependência nova com extensão C nem extra
  de recurso); a escrita é só em `~/Documents`, `~/Library` e `~/tmp`
  (a raiz `~` não é gravável); e não há forks/processos novos (hooks de
  shell `--on-*` não rodam; rede/download são do Python, que no a-Shell
  atual é o 3.13). Toda mudança no programa confere essa documentação
  antes.
- Pastas ficam dentro de `Documents`. Se reinstalar/atualizar o a-Shell
  trocar o container, o caminho antigo do config se autocorrige
  (`~/Documents/...`) sem perder a pasta — veja [[Configuração]].
- Login OAuth funciona no próprio a-Shell; sem retorno local, use
  `auth --oauth-no-browser` — veja [[Login-e-conta]].

### Pasta, iCloud e limites no iOS

- Local: `~/...` e caminho absoluto do container fora de `Documents`
  resolvem para `~/Documents/...` (ex.: `~/Qobuz Downloads` vira
  `~/Documents/Qobuz Downloads`); caminho já em `Documents` fica onde
  está. Para evitar dúvida, explicite `~/Documents/...` ou `~/...` no
  `directory` (`qobuz-dl config set directory "~/Qobuz Downloads"` ou
  `-d` no download).
- iCloud Drive do a-Shell: use o prefixo curto `icloud:` em vez do
  caminho interno inteiro — `qobuz-dl config set directory
  "icloud:Qobuz Downloads"` (aceita `icloud:Nome`, `icloud:/Nome` e
  `~iCloud/Nome`, sem distinguir maiúsculas). Pasta externa escolhida em
  Arquivos entra pelo caminho absoluto acessível (a pasta-mãe precisa
  estar acessível para o programa criar a pasta); caminho externo válido
  não é convertido para `Documents`. Se a detecção não servir,
  `QOBUZ_DL_ICLOUD` aponta para a pasta-base exata, que precisa existir.
- O destino escolhido é sempre tentado primeiro (local, externo ou
  `icloud:`): o programa cria pastas ausentes e testa a escrita com um
  arquivo de prova. Se não der para resolver/criar/gravar, usa só naquela
  operação o default local (normalmente `~/Documents/Qobuz Downloads`,
  sujeito a `QOBUZ_DL_IOS_HOME`), avisando motivo e caminho efetivo, sem
  alterar o `config.ini`; se nem o default servir, para com erro
  explícito. Falha de escrita depois que o download começa (ex.:
  `ENOSPC`) não troca de pasta nem baixa a qualidade — corrija e repita o
  mesmo comando; parcial não conta como faixa concluída.
- O programa não controla a sincronização do iCloud nem força o download
  local de arquivos sob demanda: disponibilidade e sincronização dependem
  do iOS, da conta, da rede e do armazenamento. Biblioteca no iCloud não
  copia login, configuração, bancos nem fila para outro aparelho.
- Mantenha o a-Shell em primeiro plano em downloads longos (o iOS pode
  suspendê-lo em segundo plano). Hooks de shell
  (`--on-complete`/`--on-error`/`--on-finish`) não rodam no a-Shell, pois
  o iOS não cria processos; `--events`, `--webhook`, `--ntfy` e
  `--rescan` não dependem disso. Não instale o extra `all` nem
  `requirements-dev.txt` para uso normal.

### Atalhos do iOS e fila de links

O fluxo recomendado separa adicionar o link (rápido) de baixar (longo):

1. Atalho de **adicionar link**, habilitado na folha de compartilhamento:
   ação a-Shell **Execute Command** em modo **In App** com
   `python3 -m qobuz_dl.fila adicionar "LINK"` (LINK = entrada recebida);
   mostre o retorno com **Show Result**/**Show Notification** — ele diz se
   o link foi aceito e se já há download em andamento.
2. Atalho separado de **baixar**: ação **Execute Long Command** com
   `qobuz-dl dl --atalho @fila`; depois mostre a saída. A fila processa
   até esvaziar; links com falha ficam registrados e voltam com
   `qobuz-dl fila repetir`. Conta, configuração, pasta e fila são os
   mesmos do a-Shell (fila separada por perfil; um único consumidor por
   vez — links adicionados durante um download entram para
   processamento).
3. Abra o a-Shell e mantenha-o em primeiro plano: o banner mostra fase,
   álbum e faixa e o fim traz totais e falhas. O banner precisa do
   comando `progress` do a-Shell; sem ele o banner pode sumir, mas o
   comando pode continuar. Em iPad sem título do banner, veja o item
   ativo com `python3 -m qobuz_dl.fila listar` (Execute Command).

Sem fila: Long Command com `qobuz-dl dl --atalho "URL"` (ou
`python3 -m qobuz_dl dl --atalho "URL"`); lista finita pode ir num comando
só com vários links, mas o iOS executa um Long Command por vez e o botão
de parar atua entre comandos, não no meio da lista — separe em ações
distintas para parar entre lançamentos. `--atalho-json` acrescenta um
resumo JSON para a lógica do Atalho e só vale junto com `--atalho`.
> **Publicado (2.8.3 atual):** a fila é **única e
> compartilhada** entre `udl`, Qobuz e Tidal (qualquer porta aceita
> link dos dois serviços, `qobuz-dl adicionar` confirma com o nome,
> `retry` baixa só o que faltou e o banner cabe em 32 caracteres) —
> ver [[Fila-única]]. O texto devolvido pelo Long Command passa a
> ser **só o resumo total da fila** (sem barra/aviso/log
> intermediário) e a espera aparece no banner de 32 caracteres, sem
> linha nova. Na 2.7.12 publicada vale o fluxo acima, com
> fila por programa/perfil.

Gerencie a fila com `qobuz-dl fila` / `fila adicionar|listar|nome|repetir|retry|limpar|baixar` (`retry` na publicado no PyPI (2.8.3 atual))
(ou `python3 -m qobuz_dl.fila`, útil dentro dos Atalhos). Fluxos
avançados (fila sob download ativo, watchdog, limites do banner):
`docs/IOS_ATALHO.md` no repositório.

## Android — Termux

```bash
pkg install python ffmpeg
termux-setup-storage
pip install -U qobuz-dl-ultra
qobuz-dl
```

Mesma instalação PyPI; extras só os que o aparelho aceitar (comece sem
nenhum) e `ffmpeg`/`fpcalc`, quando quiser verificação/fingerprint, são
programas do sistema, não vêm pelo pip. Sem pasta configurada, o
destino padrão é `~/storage/shared/Download/Qobuz Downloads` quando o
`termux-setup-storage` já rodou (visível nos outros apps), senão
`~/Downloads` dentro do app. Keyring costuma não existir no Termux:
use `disable_keyring = true` (login em `credentials.json` 0600).
Aparelho real continua pendente de validação.

## NAS/servidor — Docker

A imagem já traz Python, FFmpeg e os extras de capas/velocidade/letras/
análise. Use **sempre o Compose do projeto** (`docker-compose.yml` +
`docker/iniciar.py`), na pasta onde eles estão:

```bash
git clone https://github.com/kaduvercosa/qobuz-dl-ultra.git
cd qobuz-dl-ultra
docker compose run --rm qobuz-dl dl "https://play.qobuz.com/album/..."
```

Na primeira execução o assistente abre; na pasta de download aperte Enter
(o Compose liga `./musicas` e `./config` ao lado do `docker-compose.yml`,
criadas sozinhas; dentro do container a pasta é
`/home/qobuz/QobuzDownloads`). Token em `credentials.json` (600) dentro de
`./config` — nunca compartilhe essa pasta. Atualizar a imagem:
`docker compose pull`. Problemas comuns: [[Solução-de-problemas]].

Requisitos: Docker Engine com plugin Compose (Linux), Docker Desktop
(Windows/macOS) ou o runtime de containers do NAS; rede para baixar a
imagem e autenticar; assinatura ativa; leitura/escrita nas pastas
persistentes do host. Confira com `docker --version` e
`docker compose version`. Para o fluxo pronto são necessários
`docker-compose.yml` e `docker/iniciar.py` do clone — rode os comandos
nessa pasta, sem copiar arquivos para dentro do container.

Estrutura criada ao lado do Compose:

```text
qobuz-dl-ultra/
├── config/   # config.ini, credentials.json e bancos persistentes
├── musicas/  # arquivos de áudio e auxiliares
├── docker-compose.yml
└── docker/iniciar.py
```

O serviço auxiliar `permissoes` ajusta o dono dos diretórios (usa root só
para isso; a ferramenta roda como usuário sem privilégios). Antes de cada
comando, `docker/iniciar.py` testa a escrita nos volumes, abre o
assistente se a configuração não existir, corrige destino de download
fora do volume e, se alterar a configuração, guarda `config.ini.bak`
antes de regravar.

Uso diário (caminhos **do container**; biblioteca padrão
`/home/qobuz/QobuzDownloads`):

```bash
docker compose run --rm qobuz-dl dl "URL_DO_QOBUZ"
docker compose run --rm qobuz-dl tags /home/qobuz/QobuzDownloads
docker compose run --rm qobuz-dl doctor
docker compose run --rm qobuz-dl -r   # refazer o assistente
```

Sem TTY o assistente não responde às perguntas: primeira configuração sem
`-T` e sem agendador não interativo. No assistente dá para pular o login e
autenticar depois.

Volumes: `./config` monta em `/home/qobuz/.config/qobuz-dl` e `./musicas`
em `/home/qobuz/QobuzDownloads`. A configuração precisa ser a **pasta**,
não só o `config.ini` (gravação atômica, bancos e credenciais ao lado do
INI). Para caminho externo no NAS, altere só a parte antes dos dois-pontos
nos **dois** serviços (`permissoes` e `qobuz-dl`), sem mexer no caminho
interno:

```yaml
volumes:
  - ./config:/home/qobuz/.config/qobuz-dl
  - /volume1/musica:/home/qobuz/QobuzDownloads
```

O usuário do container é `qobuz`, normalmente UID 1000: se a montagem não
permitir gravação, confira `docker compose run --rm --entrypoint id
qobuz-dl` e conceda escrita ao UID/GID indicado. Em SMB/NFS ou Docker
Desktop o `chown` pode não funcionar — ajuste as permissões no
compartilhamento. Em Fedora/RHEL/CentOS com SELinux pode ser preciso `:z`
(ex.: `./musicas:/home/qobuz/QobuzDownloads:z`). Por padrão o Compose
ajusta só o diretório da biblioteca, sem percorrer o conteúdo; biblioteca
antiga de outro usuário que o `tags` precise alterar pode exigir
`chown -R qobuz:qobuz /home/qobuz/QobuzDownloads` no serviço de permissões
(lento em biblioteca grande).

Token e backup: sem keyring no container, o token fica em
`credentials.json` (0600, não criptografado) no volume `config` e persiste
entre containers — está em qualquer backup dessa pasta. Não compartilhe
`config`, não envie a issues nem inclua em Git (adicione `config/` e
`musicas/` ao `.gitignore` do checkout local) e proteja backups e
permissões do NAS. Credencial recusada/incompleta: refaça o assistente com
`docker compose run --rm qobuz-dl -r`. Backup: `cp -a config
config-backup` (contém segredo e bancos). `qobuz-dl update` não substitui
a imagem — atualizar é `docker compose pull`.

## Código-fonte e modo editável (avançado)

```bash
git clone https://github.com/kaduvercosa/qobuz-dl-ultra.git
cd qobuz-dl-ultra
pip3 install -r requirements.txt   # dependências; rode com python -m qobuz_dl
pip install -e .                   # editável: qobuz-dl/qdl apontam para o clone
pip install -e ".[watch,covers]"   # editável com extras
```

O modo editável roda a **master** (inclui o que ainda não foi publicado) e
exige o núcleo compatível dela (`ultra-core>=0.10.6,<0.11`); para
desenvolver/testar: `pip install -r requirements-dev.txt` e
`pytest -m "not slow"` (guia em `docs/DESENVOLVIMENTO.md`). Não misture
editável e PyPI no mesmo ambiente sem saber qual está valendo:
`qobuz-dl --version` + `doctor` mostram o estado.

## Extras opcionais

`pip install "qobuz-dl-ultra[extra]"` (combine com vírgula; mantenha as
aspas):

| Extra | Para quê |
| :--- | :--- |
| `speed` | rapidfuzz + brotli (fuzzy rápido, HTTP comprimido) |
| `covers` | Pillow (recompactar capa acima de 16 MB do FLAC) |
| `watch` | watchdog (`watch`/`--watch`) |
| `duplicates` | pyacoustid (`--find-duplicates`; precisa do `fpcalc`) |
| `genius` | `lyricsgenius`; dependência opcional, não faz parte da cascata padrão de letras sincronizadas |
| `analyze` | numpy (análise espectral no `inspect`) |
| `enhanced` | aiolimiter (proteção contra rajadas na API; sem ele, a ponte usa a primitiva do núcleo ou reserva local) |
| `crypto` | `cryptography` (sessão/download segmentado cifrado; sem ele o resto baixa normal, com aviso claro) |
| `keyring` | `keyring` do sistema (sem ele, login em `credentials.json` 0600, com aviso) |
| `all` | todos os acima (incl. `crypto` e `keyring`) |

`ffmpeg`/`ffprobe` (verificação/decode de áudio e ReplayGain local) e
`fpcalc` são programas do sistema, não vêm pelo pip; `fpcalc` é
necessário além do extra `duplicates`. No a-Shell, não instale extras
(acima).

# Instalação por dispositivo

Requisito: assinatura ativa do Qobuz e Python 3.10–3.15 (exceto Docker,
que já traz tudo). Depois de instalar, rode `qobuz-dl` uma vez: o
assistente de 6 etapas abre sozinho (veja [[Configuracao]] e
[[Login-e-conta]]). `qobuz-dl doctor` mostra o que está disponível no seu
aparelho; `qobuz-dl update --check` confere se há versão nova. Publicado
hoje no PyPI: **2.7.8.2** — a master tem melhorias ainda não publicadas
([[Estado-master-e-PyPI]]).

## Windows, macOS e Linux (PyPI, recomendado)

Com Python 3.10–3.15 instalado, no terminal (PowerShell/Terminal):

```bash
pip install qobuz-dl-ultra
qobuz-dl
```

Atualizar: `pip install -U ultra-core qobuz-dl-ultra` (o núcleo anda
junto; no a-Shell, idem). Também roda como `qdl` ou `python -m qobuz_dl`
de qualquer pasta.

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
- Pastas ficam dentro de `Documents`. Se reinstalar/atualizar o a-Shell
  trocar o container, o caminho antigo do config se autocorrige
  (`~/Documents/...`) sem perder a pasta — veja [[Configuracao]].
- Login OAuth funciona no próprio a-Shell; sem retorno local, use
  `auth --oauth-no-browser` — veja [[Login-e-conta]].
- Atalho do iOS ("Execute Long Command", `--atalho`): `docs/IOS_ATALHO.md`
  no repositório; a `fila` guarda os links do Atalho.

## Android — Termux

```bash
pkg install python
pip install qobuz-dl-ultra
qobuz-dl
```

Mesma instalação PyPI; extras só os que o aparelho aceitar (comece sem
nenhum) e `ffmpeg`/`fpcalc`, quando quiser verificação/fingerprint, são
programas do sistema, não vêm pelo pip.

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
`docker compose pull`. Problemas comuns: [[Solucao-de-problemas]].

## Código-fonte e modo editável (avançado)

```bash
git clone https://github.com/kaduvercosa/qobuz-dl-ultra.git
cd qobuz-dl-ultra
pip3 install -r requirements.txt   # dependências; rode com python -m qobuz_dl
pip install -e .                   # editável: qobuz-dl/qdl apontam para o clone
pip install -e ".[watch,covers]"   # editável com extras
```

O modo editável roda a **master** (inclui o que ainda não foi publicado) e
exige o núcleo compatível dela (`ultra-core>=0.9.1,<0.10`); para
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
| `genius` | letras via Genius |
| `analyze` | numpy (análise espectral no `inspect`) |
| `enhanced` | aiolimiter (proteção contra rajadas na API) |
| `all` | todos os acima |

`ffmpeg`/`ffprobe` (verificação de integridade) e `fpcalc` são programas
do sistema, não vêm pelo pip. No a-Shell, não instale extras (acima).

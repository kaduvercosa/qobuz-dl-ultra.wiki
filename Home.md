# qobuz-dl-ultra — Wiki

Baixe músicas Lossless e Hi-Res do Qobuz com metadados completos, letras,
capas, ReplayGain e organização de biblioteca. Comandos: `qobuz-dl` ou
`qdl` (também `python -m qobuz_dl`). Requer assinatura ativa do Qobuz e
Python 3.10–3.15 (exceto Docker, que já traz tudo). Projeto
independente, sem afiliação com o Qobuz; use de acordo com os termos do
serviço e a legislação aplicável. Licença GPL-3.0 (créditos completos no
README do repositório).

- **Publicado no PyPI: 2.7.12** (2026-12-22, release `v2.7.12`; núcleo
  `ultra-core` atual **0.9.4**, pin `ultra-core>=0.9.1,<0.10`). É a
  versão que o `pip install` entrega, já com a fatia cross-platform
  (Windows/macOS/Linux/iOS-a-Shell/Termux), as correções de caminho do
  Windows e a normalização de `get_track_url`. As tags `v2.7.10` e
  `v2.7.11` foram queimadas sem publicação no PyPI — não procure essas
  versões. Detalhe honesto em [[Estado-master-e-PyPI]].
- Novidades da 2.7.12: **tradução automática de letras opt-in** (padrão
  desligada; só entra sem tradução humana e o `COMMENT` marca
  `tradução automática`), **pasta só com o artista principal**
  (`{album_artist}`/`{artist}` da pasta mostram só o 1º artista; tags e
  créditos continuam completos; `organize --dry-run` reorganiza as
  pastas existentes) e `cryptography`/`keyring` como **extras
  opcionais** (`crypto`/`keyring`, com degradação elegante sem eles).
- **Na `master`, ainda não lançado** (conferido em 2026-12-24; quem
  instala do PyPI continua na 2.7.12): **fila única compartilhada**
  `udl`/Qobuz/Tidal com `qobuz-dl adicionar`, `retry` baixando só o
  que faltou/falhou e Atalho em telas de até 32 caracteres
  ([[Fila-única]]), **COMMENT com categorias e endereço fixo**
  (01–08, nota na 08), `organize` levando arquivos relacionados e
  removendo pasta esvaziada, desempenho dos outros modos (um parse
  por faixa, caches/inventário), `inspect` degradando com numpy
  incompatível, nome do conteúdo ao adicionar por qualquer porta,
  **aviso de demora** (nenhuma espera fica muda: linha viva aos 5 s,
  espera conhecida de 4 s ou mais imediata, permanente aos 30 s;
  `QOBUZ_DL_DEMORA=off|quiet|json` — [[Home-e-terminal]]) e o
  resultado do Atalho sendo **só o resumo total da fila**, sem
  barra/aviso/log intermediário ([[Fila-única]]), **faixa avulsa
  direta nomeada no resumo** (`Artista — Título` em sucesso/parcial/
  falha/já existia, PR #119), auditoria proxy/docs (PR #120) e
  pre-commit/piso do Ruff alinhados ao CI (v0.17.8, PR #121;
  head `c9726f3`).
  Detalhe em [[Estado-master-e-PyPI]].
- Núcleo compartilhado `ultra-core` com os programas irmãos
  (tidal-dl-ultra, amazon-music-ultra, deezer-dl-ultra) e o orquestrador
  `udl`/`ultra-dl`, **publicado** no ultra-core — veja
  [[Orquestrador-udl]].
- A qualidade mostrada é sempre a **real do conteúdo**, nunca o teto do
  nível configurado — veja [[Qualidade-real]].

## Comece

```bash
python -m pip install qobuz-dl-ultra
qobuz-dl login
qobuz-dl dl "<URL do Qobuz>"
```

`dl` aceita álbum, faixa, artista, gravadora, playlist e arquivo de texto
com uma URL por linha; `--dry-run` simula sem gravar e entradas concluídas
de uma lista são marcadas `[DONE]` e ignoradas na execução seguinte.
Detalhes em [[Comandos]] e [[Login-e-conta]].

## Páginas

- [[Instalação-por-dispositivo]] — iPhone/iPad (a-Shell, iCloud, Atalhos
  e fila), Android (Termux), Windows, macOS, Linux, Docker/NAS (volumes,
  permissões, backup), código-fonte editável e extras opcionais.
- [[Login-e-conta]] — OAuth, token manual, onde o login fica, perfis.
- [[Comandos]] — todos os comandos, atalhos, flags globais e códigos de
  saída.
- [[Home-e-terminal]] — home/logo/versão cinza, ajuda, painéis, cor e
  aviso de demora (master, ainda não lançado).
- [[Configuração]] — assistente de 6 etapas, `config.ini`, chaves.
- [[Qualidade-real]] — pedida × entregue, álbum misto, pasta `[FLAC 24/96]`.
- [[Inspect-COMMENT-e-links]] — `inspect`, painel `COMMENT` e links OSC 8
  segmentados dentro do retângulo.
- [[Biblioteca-e-templates]] — catálogo/scan/favoritos, tags e capas,
  letras, templates (variáveis e exemplos), eventos/hooks.
- [[Desempenho-e-paralelismo]] — downloads paralelos, pipeline, partes,
  segmentos, capa reutilizada por álbum e como ajustar sem estourar
  conexão/disco.
- [[Fila-única]] — fila única `udl`/Qobuz/Tidal, `adicionar`, `retry`,
  Atalho em 32 caracteres e resultado só com o resumo total da fila
  (master, ainda não lançado).
- [[Orquestrador-udl]] — um comando só para Qobuz/Tidal pela URL, com
  `udl search` perguntando Qobuz, Tidal ou Ambos e home com logo/versão cinza.
- [[Python-3.10-a-3.15]] — versões suportadas e matriz de CI.
- [[Cross-platform]] — Windows/macOS/Linux/iOS/Termux na 2.7.12
  publicada e o que vale em todo sistema.
- [[Canário-e-CI]] — canário diário da API, CI Windows/macOS/Linux e
  qualidade, desenvolvimento (checkout, testes, a-Shell) e releases.
- [[Estado-master-e-PyPI]] — o que está publicado × o que só está na master.
- [[Solução-de-problemas]] — login, pasta, rede, Docker e códigos de saída.

A referência detalhada continua no repositório: `README.md`, `CHANGELOG.md`
e `docs/` (COMANDOS gerado do parser, BIBLIOTECA, FUNCIONALIDADES,
TEMPLATES, EVENTOS_E_HOOKS, IOS_ATALHO, MODO_INTERATIVO, API_QOBUZ,
AUTH_OAUTH, config.example.ini). Esta wiki resume e aponta; em
divergência, vale o repositório na mesma versão.

## Limites importantes

Downloads exigem login e rede. Recursos que dependem de FFmpeg, Pillow,
`fpcalc` ou extras Python só funcionam com os requisitos instalados. No
iOS, o sistema pode suspender o a-Shell em segundo plano — downloads
longos ficam em primeiro plano. Atalhos e caminhos externos (iCloud) não
sincronizam configuração, credenciais, bancos nem fila entre dispositivos.

## Projetos relacionados e referências

- [Repositório do qobuz-dl-ultra](https://github.com/kaduvercosa/qobuz-dl-ultra) · [PyPI](https://pypi.org/project/qobuz-dl-ultra/) · [tidal-dl-ultra](https://github.com/kaduvercosa/tidal-dl-ultra) · [ultra-core](https://github.com/kaduvercosa/ultra-core)
- No repositório: [FUNCIONALIDADES](https://github.com/kaduvercosa/qobuz-dl-ultra/blob/master/docs/FUNCIONALIDADES.md), [COMANDOS](https://github.com/kaduvercosa/qobuz-dl-ultra/blob/master/docs/COMANDOS.md), [TEMPLATES](https://github.com/kaduvercosa/qobuz-dl-ultra/blob/master/docs/TEMPLATES.md), [MODO_INTERATIVO](https://github.com/kaduvercosa/qobuz-dl-ultra/blob/master/docs/MODO_INTERATIVO.md), [EVENTOS_E_HOOKS](https://github.com/kaduvercosa/qobuz-dl-ultra/blob/master/docs/EVENTOS_E_HOOKS.md), [IOS_ATALHO](https://github.com/kaduvercosa/qobuz-dl-ultra/blob/master/docs/IOS_ATALHO.md), [BIBLIOTECA](https://github.com/kaduvercosa/qobuz-dl-ultra/blob/master/docs/BIBLIOTECA.md), [AUTH_OAUTH](https://github.com/kaduvercosa/qobuz-dl-ultra/blob/master/docs/AUTH_OAUTH.md) e [DESENVOLVIMENTO](https://github.com/kaduvercosa/qobuz-dl-ultra/blob/master/docs/DESENVOLVIMENTO.md).

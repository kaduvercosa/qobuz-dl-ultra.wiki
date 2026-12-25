# Estado: master × PyPI

> Conferido em 2026-12-25: **qobuz-dl-ultra 2.8.1 publicada no PyPI**
> (release `v2.8.1` sobre o commit `fff55cb`, PR #128 de pin) e
> **ultra-core 0.10.4** publicado primeiro (pin
> `ultra-core>=0.10.4,<0.11`). A `master` segue declarando `2.8.1`,
> sem código não lançado além de sincronização de documentação
> pós-release. Esta página envelhece: em divergência, valem o
> `CHANGELOG.md` do repositório e a página do pacote no PyPI.

## Publicado (o que o `pip install` entrega)

- **qobuz-dl-ultra 2.8.1** (2026-12-25): progresso escalonado do
  Atalho (nome + etapa inteira em até 32 caracteres; letra com
  provedor + sincronizada numa tela só, ex.: `LRCRED - sincronizada`),
  anel de progresso cumulativo na rodada inteira (fila/`retry`/
  delegado somam offset, sem o iOS cancelar por timeout), heartbeat
  só no Atalho (nunca intercalado na árvore do terminal), diff do
  COMMENT sem cabeçalho duplicado e pin do núcleo em 0.10.4.
- **2.8.0** (2026-12-24): fila única compartilhada `udl`/Qobuz/Tidal,
  `retry` baixando de fato o que faltou/falhou, COMMENT com categorias
  e endereço fixo (01–08), `organize` com arquivos relacionados e
  pasta esvaziada removida, aviso de demora, login/retroativo e
  desempenho dos modos. Resumo do Atalho nomeia cada item
  (`Artista — Título`) e devolve só o resumo total da fila.
- **2.7.12** (2026-12-22): cross-platform
  (Windows/macOS/Linux/iOS-a-Shell/Termux), tradução automática de
  letras opt-in, pasta só com o artista principal e extras opcionais
  `crypto`/`keyring`. As tags `v2.7.10` e `v2.7.11` foram queimadas
  sem publicação no PyPI — não há o que instalar dessas versões.
- O orquestrador `udl`/`ultra-dl` está **publicado** no ultra-core —
  veja [[Orquestrador-udl]].

## Master × PyPI agora

- PyPI e `master` estão na **mesma versão de código (2.8.1)**; a
  `master` só recebe sincronização de documentação pós-release até o
  próximo bump. Quem instala do PyPI recebe o mesmo comportamento de
  quem roda a `master` editável, salvo documentação.
- Publicação (tag, release, PyPI) é decisão separada do merge; as
  notas de cada release são as do changelog automático do GitHub,
  sem descrição manual (release criada com corpo vazio e editada só
  com o artifact integral depois que o workflow termina).

## Pendências honestas

- **Validação em aparelho real:** álbum pelo Atalho sem timeout e sem
  heartbeat no terminal, conta Qobuz real e Windows/macOS/Termux
  reais continuam sendo validação manual do dono; CI verde não é
  aparelho real.
- **Secrets de e-mail do CI:** o alerta por e-mail dos workflows
  depende de secrets de SMTP válidos no repositório; confira sempre a
  aba Actions (ausência de e-mail não prova que passou) — veja
  [[Canário-e-CI]].

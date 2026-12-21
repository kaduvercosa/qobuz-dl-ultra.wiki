# Estado: master × PyPI

> Conferido em 2026-12-21 contra a branch `master` do GitHub
> (`kaduvercosa/qobuz-dl-ultra`, commit `fc2193dd`, merge do PR #78) e o
> PyPI. Esta página envelhece: em divergência, valem o `CHANGELOG.md` do
> repositório e a página do pacote no PyPI.

## Publicado (o que o `pip install` entrega)

- **qobuz-dl-ultra 2.7.8.2** no PyPI (seção datada de 2026-12-19 no
  `CHANGELOG.md`). É a instalação recomendada em todos os dispositivos —
  veja [[Instalação-por-dispositivo]].
- O núcleo compartilhado publicado é o **ultra-core 0.9.1**.

## Master (mergeado, ainda NÃO publicado)

A `master` continua declarando `__version__ = "2.7.8.2"` e acumula a seção
**Não lançado** do `CHANGELOG.md` — ou seja, quem instala pelo PyPI
**ainda não tem** estas melhorias, e a home mostra a mesma versão:

- Pool de downloads com backpressure sobre o ultra-core 0.9.1
  (`ultra-core>=0.9.1,<0.10` no `pyproject.toml` da master) e desempenho
  dos downloads paralelos — veja [[Desempenho-e-paralelismo]].
- Fatia de desempenho restante pós-2.7.8.2 (capa reutilizada por álbum
  com aviso único, dedup de chamadas, cliente HTTP do lote, prefetch,
  SQLite em lote), também ainda não publicada — o `pip install` ainda
  não a traz; confira o `CHANGELOG.md` para o estado exato do merge.
- `inspect` com painel `COMMENT` destrinchado e links segmentados OSC 8
  dentro do retângulo — veja [[Inspect-COMMENT-e-links]].
- Home igual ao tidal: logo em `accent_color`, versão em cinza centrada
  abaixo — veja [[Home-e-terminal]].
- Autocorreção da pasta de container iOS antigo; `config set` mostrando o
  Antes real; `accent_color` por nome de cor; `NO_PROXY` malformado sem
  derrubar o programa.
- Portões de qualidade bloqueantes e Python 3.15 na matriz de CI — veja
  [[Canário-e-CI]] e [[Python-3.10-a-3.15]].
- O orquestrador `udl`/`ultra-dl` está mergeado no ultra-core, mas também
  **não publicado** — veja [[Orquestrador-udl]].

Para usar a master antes da publicação, só em modo editável a partir do
clone (veja [[Instalação-por-dispositivo]]), sabendo que é código em
andamento. Publicação (tag, release, PyPI) é decisão separada do merge;
quando sair, as notas da release são as do changelog automático do
GitHub, sem descrição manual, e o workflow confere tag × `__version__`
antes de publicar. Ao publicar, esta página deve ser refeita na mesma
fatia.

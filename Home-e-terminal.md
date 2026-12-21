# Home e terminal

`qobuz-dl` sem argumentos (e `qobuz-dl --help`/`-h`) abre a tela inicial;
se a configuração ainda não existe ou está incompleta, abre o assistente
de primeira configuração (veja [[Configuração]]). `qdl` e
`python -m qobuz_dl` são o mesmo programa.

## Desenho da home

Mesmo desenho do tidal-dl-ultra: **logo em bloco na cor de destaque**
(`accent_color`) e, logo abaixo dele, a **versão em cinza e centrada**
(`qobuz-dl vX`); depois linha em branco, `Uso:`, início rápido e comandos
em painéis. Sem cor/TTY (`NO_COLOR`, pipe), a versão sai centrada em texto
puro, sem ANSI.

A home do orquestrador `udl` segue o mesmo desenho (logo `ULTRA`/`CORE`
em destaque, versão do ultra-core em cinza abaixo) — veja
[[Orquestrador-udl]].

Regra de cor em toda a interface: só **comandos e rótulos antes de `:`**
levam a cor de destaque; explicações e valores ficam na cor padrão do
terminal. Painéis têm largura única adaptada à tela (`min(72, terminal-1)`
no resumo), sem estourar no celular/a-Shell.

## Ajuda por comando

`qobuz-dl <comando> --help` usa os mesmos painéis: **Uso** (com exemplo
pronto), **Argumentos** e **Opções**. Nos comandos de download (`dl`,
`search`, `lucky`) as opções vêm separadas por assunto, na ordem de uso
(busca → qualidade → pastas e nomes → letras → tags → créditos, depois
capa, discos e saída); a ajuda do `dl`/`search` termina com o painel
**Chaves de formato** (`-ff`/`-fbff`/`-tf`). Com 96+ colunas as opções
ficam em duas colunas; em tela estreita viram cartões empilhados.
Referência completa gerada do parser: `docs/COMANDOS.md` no repositório.

## Download e resumo

- Árvore de downloads paralelos com o mesmo índice em todo lugar, sempre
  com zero à esquerda: álbum de 1 disco `[01/03]`, vários discos
  `[01.01]`, faixa avulsa `[03/12]` (total conhecido) e playlist
  `[01/20]`.
- Resumo final no desenho único: itens resumidos (primeiros 5 +
  `… e mais N faixas`; falhas e puladas sempre todas, com motivo),
  qualidade real agrupada e decimais com vírgula (`9,8 MB/s`).
- Sem login: uma linha limpa e o comando sugerido, sem traceback.
- Ctrl+C sai com código 130, sem tarefa órfã.

## Densidade, layout e cor

`--ui auto|compact|comfortable` (densidade; `auto` detecta a largura) e
`--layout auto|cartao|compacto|tabela` (seletor interativo;
`interactive_layout` no `config.ini`). `--no-color`/`NO_COLOR` desliga as
cores ANSI; `-v`/`--quiet`/`--log-level` controlam o diagnóstico. A cor de
destaque aceita nome (`red`, `vermelho`, `azul`…) ou `R;G;B` — veja
[[Configuração]].

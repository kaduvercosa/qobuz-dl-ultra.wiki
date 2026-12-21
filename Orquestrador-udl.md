# Orquestrador `udl` / `ultra-dl`

Um comando só, do núcleo compartilhado `ultra-core`, que reconhece o
programa pela URL (Qobuz ou Tidal, hosts/subdomínios e prefixos) e repassa
comandos e flags para o programa certo:

```bash
udl "https://play.qobuz.com/album/..."
udl @lista.txt          # lote misto Qobuz + Tidal
udl --simular "URL"     # mostra o que faria, sem baixar
python3 -m ultra_core   # mesma CLI
```

Também tem busca/comparação entre catálogos, fila, `doctor` e configuração
própria em `Documents/.ultra-dl`. Se o programa da URL não estiver
instalado, o `udl` avisa com a instrução de instalação do seu dispositivo
(iOS/a-Shell, Termux, Windows, macOS, Linux) sem bloquear o outro programa;
programa instalado mas quebrado vira aviso claro, sem traceback.

> Estado: o orquestrador está mergeado no `ultra-core` mas **ainda não
> publicado** — por enquanto só aparece com o núcleo instalado em modo
> editável. Quando publicar, esta página passa a valer para a instalação
> comum (`pip install -U ultra-core qobuz-dl-ultra tidal-dl-ultra`).
> Dedup entre catálogos por ISRC, comparação de qualidade real antes de
> baixar e histórico unificado estão anotados como próximos passos, ainda
> não implementados.

A home do `udl` segue o mesmo desenho dos programas (logo ULTRA/CORE em
destaque), mergeada no ultra-core em 2026-12-21 — também ainda não
publicada. Estado geral master × PyPI: [[Estado-master-e-PyPI]].

# Letras

O programa aceita letras sincronizadas e pode salvá-las embutidas nas tags e em arquivos `.lrc`. A busca ocorre ao baixar quando letras estão habilitadas; `--no-lyrics` desativa a busca nessa execução. O comportamento é controlado por `lyrics`, `lyrics_providers`, `lyrics_translation_lang`, `lyrics_word_sync`, `embed_lyrics` e `save_lrc`.

## Provedores e traduções

A cascata inclui Qobuz, LrcRed, BetterLyrics, BiniLyrics, Musixmatch, Unison, LyricsPlus, SimpMusic, LRCLIB, KuGou e Megalobiz. A seleção pode ser restringida com `--provedor`/`--lyrics-provider` ou `lyrics_providers`; fontes aceitas incluem `qobuz`, `lrcred`, `betterlyrics`, `binilyrics`, `lyricsplus`, `simpmusic`, `musixmatch`, `lrclib`, `unison`, `kugou` e `megalobiz`. O programa exige sincronização. Quando uma fonte só oferece texto sem timestamps, não usa essa letra.

`lyrics_translation_lang` escolhe o idioma da tradução, com `pt` como padrão do modelo de configuração. Traduções são aproveitadas quando a fonte as fornece sincronizadas e compatíveis; não há tradução automática criada pelo aplicativo. `QOBUZ_DL_MXM_TRADUCAO=off` desliga apenas a consulta de tradução do Musixmatch. SimpMusic só pode ser consultado quando há um YouTube video ID nos metadados. Letras em sincronia por palavra podem ser mantidas com `--lyrics-word-sync`; muitos players mostram apenas a sincronia por linha.

## Onde gravar

| Opção | Resultado |
|---|---|
| `--no-lrc-files` | desliga os arquivos `.lrc` externos |
| `--no-embed-lyrics` | não embute a letra no arquivo de áudio |
| `embed_lyrics = false` | mantém apenas a saída externa, se habilitada |
| `--no-lyrics` | não procura nem injeta letras nesta sessão |

A forma de saída depende da combinação entre busca, gravação externa e incorporação. FLAC, MP3 e M4A são formatos usados pelo pipeline de tags/letras; confira a ajuda para opções da versão instalada.

## Pausas instrumentais

A linha `♪ ♪ ♪` pode marcar pausa instrumental longa em letra fornecida pelo Qobuz. Só é inserida quando o Qobuz registra uma linha vazia entre versos e o intervalo real é de pelo menos 3 segundos. Letras de outras fontes não recebem esse marcador automaticamente.

## Completar uma biblioteca existente

```bash
qobuz-dl lyrics "~/Music"
qobuz-dl lyrics --dry-run "~/Music"
qobuz-dl lyrics --force "~/Music"
qobuz-dl lyrics --limit 50 --max-workers 3 "~/Music"
qobuz-dl lyrics --refazer-pausas --dry-run "~/Music"
qobuz-dl lyrics --undo-list
qobuz-dl lyrics --undo
```

`lyrics` procura letras para arquivos existentes, sem baixar o áudio. `--force` substitui letras existentes. `--dry-run` não grava letras, arquivos `.lrc` nem progresso. `--resume` continua uma execução interrompida; `--incremental` pula arquivos processados que não mudaram. As execuções registram progresso e journal para permitir retomar e desfazer. `--undo` restaura o journal mais recente; `--undo-list` lista execuções disponíveis. Se o arquivo foi modificado depois, a reversão normal o preserva e reporta o conflito; `--undo-force` força a restauração.

`--refazer-pausas` é modo separado: corrige marcadores antigos do Qobuz, sem inserir letras ausentes nem substituir as de outros provedores. Ele não combina com `--resume` ou `--incremental`.

Para injetar letras em arquivos novos automaticamente, use `qobuz-dl watch PASTA`; requer o extra `watch`. Veja [[Instalação]].

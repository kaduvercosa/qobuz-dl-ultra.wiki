# Letras

O qobuz-dl-ultra busca letras **sincronizadas** e grava em duas formas: embutidas nas tags (FLAC/MP3/M4A, com o idioma certo no frame USLT) e em arquivos `.lrc` ao lado da faixa. A lógica vem do [ultra-core](https://github.com/kaduvercosa/ultra-core), o mesmo núcleo do tidal-dl-ultra.

## Provedores

O Qobuz é a primeira fonte. Depois entra uma cascata de provedores: LrcRed, BetterLyrics, BiniLyrics, Musixmatch, Unison, LyricsPlus, SimpMusic, LRCLIB, KuGou e Megalobiz. Só letra sincronizada é aceita; letra plana é descartada.

- Escolha os provedores com `--provedor` ou a chave `lyrics_providers`.
- Tradução: `lyrics_translation_lang` define o idioma. As traduções passam por checagens de completude, versão e idioma.
- `lyrics_word_sync` ativa a sincronia por palavra quando a fonte oferece.
- `QOBUZ_DL_MXM_TRADUCAO=off` desliga só a tradução do Musixmatch.
- O HTTP é resiliente: cooldown de erro 429 e orçamento de espera por fonte.

## Onde gravar

| Opção | Efeito |
|---|---|
| `--no-lrc-files` (`no_lrc_files`) | só embutida nas tags, sem `.lrc` externo |
| `embed_lyrics = false` | só o `.lrc` |

## Pausas instrumentais `♪ ♪ ♪`

Em trechos instrumentais longos a letra ganha uma linha `♪ ♪ ♪`, para o player não ficar parado no último verso. O símbolo só entra quando **as duas** condições forem verdadeiras:

1. o Qobuz marcou a pausa na letra (linha vazia entre os versos);
2. o silêncio real, do fim de um verso ao início do próximo, tem **3 segundos ou mais**.

Só a letra vinda do Qobuz recebe o símbolo. As de outros provedores ficam como vieram.

## Letras em arquivos já baixados

```bash
qobuz-dl lyrics "PASTA"                       # completa o que falta
qobuz-dl lyrics --dry-run "PASTA"             # simula
qobuz-dl lyrics --force "PASTA"               # substitui letras existentes
qobuz-dl lyrics --refazer-pausas "PASTA"      # refaz só as pausas ♪ de letras antigas do Qobuz
qobuz-dl lyrics --undo                        # desfaz a última execução
qobuz-dl lyrics --limit 50 --max-workers 3 "PASTA"
qobuz-dl watch "PASTA"                        # injeta letras em arquivos novos (extra: watch)
```

Para conferir as pausas de uma faixa sem baixar nada (código-fonte): `python3 -m tests.manual.ver_pausas_qobuz <URL_DA_FAIXA>`.

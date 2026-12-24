# Inspect, COMMENT e links clicáveis

`qobuz-dl inspect [ARQUIVO_OU_PASTA]` mostra tudo de uma faixa local:
dados técnicos (codec, qualidade, bitrate real, encoder, MD5 do FLAC),
tags agrupadas por assunto (o que não couber vai para "Outras tags", nada
some), capas embutidas, letras (embutida, sincronizada, `.lrc` ao lado),
diagnóstico, autenticidade e os painéis `COMMENT` e `LINKS`. Sem
argumento, começa na pasta do `config.ini`. Funciona com FLAC, MP3,
M4A/ALAC, Ogg Vorbis e Opus.

| Opção | O que faz |
| :--- | :--- |
| `--resumo` | Resume todas as faixas da pasta (formato, qualidade, capa, problemas) sem abrir o navegador |
| `--auditar` | Com pasta: confere se nome da pasta e comentário batem com a qualidade real do áudio (só leitura; implica `--resumo`) |
| `--json` | Só o JSON do relatório (para scripts); com pasta, o resumo dela |
| `--completo` | Também decodifica o áudio inteiro (integridade) e mede volume/pico com o ffmpeg |
| `--sem-espectro` | Pula a análise espectral de autenticidade (bem mais rápido, ideal no celular) |
| `--comparar` | Compara o arquivo com o Qobuz e mostra o que o `tags` mudaria (simulação; precisa de login) |
| `--abrir DESTINO` | Abre no app o link gravado: `qobuz`, `album`, `artista`, `apple` ou `apple-album` (no a-Shell, pelo comando `open`) |

A análise espectral usa o extra `analyze` (numpy); veja
[[Instalação-por-dispositivo]].

## Painel COMMENT destrinchado

O comentário não aparece como bloco único: ganha painel próprio, na mesma
largura dos demais painéis, com **cada parte na sua linha** e o rótulo em
`accent_color` — `Fonte:`, `Qualidade:`, `Máx. no Qobuz:`, `Hi-res:`,
`Duração:`, `Tipo:`, `Lançamento:`, `Trk ID:`, capa, letra e notas do
usuário — e os links em linhas próprias. Vale para o formato atual (uma
parte por linha), para o antigo do MP3 (linha única separada por ` | `) e
para o relatório simples. Linhas suas no comentário (nota pessoal etc.)
sobrevivem à remontagem; valor existente nunca é apagado com vazio.

## Links segmentados dentro do retângulo

Nos painéis `LINKS` e `COMMENT`, cada link tem rótulo legível
(`Faixa no Qobuz:`, `Álbum na Apple Music:`) e a URL **quebra visualmente
para a linha de baixo dentro do retângulo**, sem vazar da borda e sem
alargar o painel — mesmo em tela estreita de celular. Cada segmento
visual é um link OSC 8 com o endereço inteiro e o mesmo `id`: tocar ou
clicar em **qualquer pedaço abre o endereço inteiro**, é um link só,
partido só na tela, e a concatenação dos segmentos é a URL exata.

O mesmo desenho vale para a URL do `sync-playlist`, para o
`inspect --abrir`, para o perfil que não abriu no `artists` e para os
links de autorização do OAuth/`tidal-login`. Sem cor/TTY (`NO_COLOR`,
pipe) ou no modo Atalho do iOS, cada URL sai inteira numa linha só, fora
do painel, pronta para copiar.

No a-Shell, o toque usa o OSC 8: o terminal dele é o SwiftTerm (que
documenta suporte a hyperlinks OSC 8) e o app implementa
`requestOpenLink`, abrindo a URI inteira recebida do segmento tocado —
conferido no código de `holzschu/a-shell` em 2026-12-22, quando a
thread de review do PR #76 sobre links longos foi resolvida com essa
evidência. A validação do toque no iPhone/a-Shell real continua sendo
o passo manual que confirma no aparelho; sem cor/TTY, a URL inteira
numa linha só continua sendo o caminho copiável.

Os links também são gravados em tags próprias (FLAC:
`QOBUZ_APP_*_URL`/`APPLE_MUSIC_*_URL`; MP3: frames `WXXX`), acompanhando
o `COMMENT`; `--no-link-tags` (ou `no_link_tags = true`) desliga.

## COMMENT com categorias (master, ainda não lançado)

Na `master` (ainda não no PyPI; a 2.7.12 traz o COMMENT destrinchado
sem categorias), cada parte do COMMENT mora num slot de endereço
fixo — `01 ORIGEM`, `02 QUALIDADE`, `03 FAIXA`, `04 LINKS DO
SERVIÇO`, `05 LINKS EXTERNOS`, `06 CAPA`, `07 LETRA`, `08 NOTAS` —
com cabeçalho de categoria só no painel (nunca gravado na tag), slot
vazio colapsando sem placeholder e nota sua sempre na categoria 08,
no fim. Valor novo troca só o slot dele; o `tags` retroativo força a
ordem canônica mesmo quando a única mudança é reordenar. Também na
master: numpy presente mas incompatível (visto no a-Shell) degrada a
análise espectral opcional com motivo em pt-BR, sem derrubar o
relatório nem marcar o áudio como corrompido.

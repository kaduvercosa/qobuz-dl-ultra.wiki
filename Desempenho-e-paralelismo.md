# Desempenho e paralelismo

Como o download paralelo funciona na master (pós-2.7.8.2, ainda não
publicado — veja [[Estado-master-e-PyPI]]):

- **Pool com backpressure**: número fixo de workers consumindo fila limitada
  (`workers × 2`) do núcleo `ultra-core`; lote enorme não enfileira tudo de
  uma vez nem cria uma tarefa por faixa. `max_workers` (padrão 3, teto 16) é
  o teto de faixas simultâneas — e vale no total, mesmo com lotes simultâneos
  (semáforo compartilhado entre chamadas).
- **Pipeline**: ao terminar de baixar, a faixa libera a vaga de rede e segue
  para o pós (tags, capa, letras, verificação) em vagas próprias
  (até 4). A próxima faixa já começa; o teto de downloads não muda.
- **Partes por arquivo** (`download_parts`, padrão 1, teto 4): arquivo
  grande baixa em faixas Range paralelas, dentro de um orçamento total de
  16 conexões dividido entre as faixas simultâneas — subir `max_workers`
  reduz as partes por arquivo em vez de multiplicar conexões.
- **Segmentos**: janela deslizante — um segmento lento não segura os outros
  workers; teto de `2 × workers` segmentos em memória, decrypt ao chegar e
  gravação em ordem, sem acumular a faixa inteira na memória.
- **Escrita**: fluxo único com escritor coalescido (blocos de 1 MiB, fila
  limitada; a rede não espera a escrita de cada pedaço) e partes gravando
  com `os.pwrite` num arquivo só, sem seek compartilhado.
- **Pós dentro da faixa**: letras do Qobuz (original + tradução em
  paralelo) e lista completa de faixas são pré-buscadas junto do download;
  verificação de integridade e probe de qualidade rodam sobrepostos. O pool
  pesado (tags/verificação) é dimensionado pela CPU (piso 4, teto 8).
- **Cliente HTTP único** reutilizado (HTTP/2 quando o extra `h2` está
  instalado), keepalive alinhado às conexões (32/32), chunk de 1 MiB,
  escrita e digest fora do event loop, pools de threads separados para
  trabalho pesado e para letras (teto 3, por causa do limite 429 dos
  provedores), varredura de pasta com leitura de tags em paralelo e barra
  de progresso com redraw no máximo 10×/s.
- **API com ritmo**: `requests_per_minute` padrão 480 protege contra rajadas.

## Como ajustar

- Rede rápida e disco rápido: suba `max_workers` aos poucos (ex.: 5–8) e,
  para álbuns Hi-Res grandes, `download_parts = 2`–`4`. Observe se o ganho
  continua; além do ponto de saturação só aumenta espera e risco de 429.
- a-Shell/iPhone: mantenha perto do padrão (3). O limite ali é CPU
  (tags/remux), disco do aparelho e arquivos abertos, não a rede.
- `adaptive_workers = true` deixa o teto cair pela metade em falha/limite do
  servidor e subir de volta aos poucos, nunca acima do `max_workers`.
- `limit_rate` limita a banda total quando você precisa da rede para outra
  coisa.

## Limites honestos

Paralelismo tira tempo ocioso; não acelera CDN lenta, limite de banda,
rate limit da API, disco/iCloud lento nem provedor de letra em cooldown.
A qualidade entregue continua sendo a real do conteúdo, e tags/pastas não
mudam com nenhum ajuste de desempenho.

## Medido (benchmark offline)

`tools/benchmark_desempenho.py` no repositório mede o desenho com latência
simulada (sem rede real), antes/depois na mesma máquina: fluxo único
16 MiB em pedaços de 16 KiB 0,058 s → 0,017 s; partes ×4 0,079 s →
0,012 s; segmentos com um lento por janela 1,259 s → 0,672 s; pool pesado
0,202 s → 0,102 s; varredura de 240 arquivos 0,503 s → 0,065 s; barra
2.000 redraws → 2. São tetos do desenho, não promessa em rede real.

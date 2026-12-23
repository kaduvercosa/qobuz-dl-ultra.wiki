# Desempenho e paralelismo

Como o download paralelo funciona (publicado desde a 2.7.9 e presente
na 2.7.12 atual; estado master × PyPI em [[Estado-master-e-PyPI]]):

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
- **Cliente HTTP único** reutilizado (HTTP/2 e SOCKS pelo
  `httpx[http2,socks]` do núcleo), keepalive alinhado às conexões (32/32), chunk de 1 MiB,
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

## Capa reutilizada por álbum (com aviso)

O reuso segue o tipo do download: **álbum** busca a capa uma vez e
reutiliza os mesmos bytes em todas as faixas; **playlist** agrupa as
faixas pelo álbum de origem (12 faixas de 3 álbuns = 3 buscas de capa,
não 12); **faixa avulsa** busca só a dela. Faixas paralelas do mesmo
álbum compartilham a mesma busca em voo, o cache do lote tem teto de
memória (despeja o álbum concluído mais antigo) e falha de busca não
fica cacheada — a próxima faixa tenta de novo.

Quando há reuso, o terminal **avisa uma única vez por álbum** que a
capa do álbum está sendo reutilizada em todas as faixas (na playlist,
uma vez por álbum agrupado), sem repetir a nota de capa em cada faixa.
Faixa avulsa não mostra aviso de reuso e mantém o rótulo normal da
fonte da capa. A fonte e a qualidade da capa não mudam com o reuso —
veja [[Biblioteca-e-templates]].

## Menos requisições repetidas

- URLs de download e leituras de metadados idênticas pedidas ao mesmo
  tempo compartilham uma chamada só à API; o stream já obtido na sonda
  do álbum/faixa é reaproveitado no download (URL fresca só em fallback
  de qualidade, segmentado ou falha da reaproveitada, que renova uma
  vez).
- O lote inteiro usa um cliente HTTP compartilhado, com keepalive entre
  faixas e álbuns; ele só fecha quando o último item termina, e cancelar
  um álbum não derruba os vizinhos.
- Prefetch dos metadados do próximo álbum/faixa durante a espera da
  vaga; `--delay` é uma espera por faixa, sem dupla contagem.
- Download segmentado amostra o tamanho com no máximo 6 requisições
  HEAD; a estatística final usa os bytes reais transferidos.
- Executores dedicados para escrita, pós-processamento, varredura e
  letras, em vez de disputar o executor padrão; MP3 grava tags e capa
  num save só quando a capa é JPEG/PNG legível (FLAC mantém o segundo
  save de vendor/padding); histórico, índice da biblioteca e registro
  de playlist gravam em lote (uma transação); `sync`, duplicatas e
  retroativos de tags/letras leem em janela paralela, um job por
  arquivo.

> Estado: capa por tipo e os itens desta seção estão publicados no
> PyPI (desde a 2.7.9, presentes na **2.7.12** atual) — veja
> [[Estado-master-e-PyPI]].

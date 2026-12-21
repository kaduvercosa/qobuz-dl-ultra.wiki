# Qualidade real

No Qobuz, a qualidade que você pede nem sempre é a qualidade que o álbum tem. O qobuz-dl-ultra deixa isso explícito: ele pede a melhor qualidade permitida pelo seu plano, baixa o que o serviço realmente entrega e registra a qualidade real no arquivo, sem "inflar" números.

## Códigos de qualidade

| Código | Formato | Uso típico |
|---|---|---|
| `5` | MP3 320 kbps | Espaço pequeno, celular, carro |
| `6` | FLAC 16-bit/44.1 kHz (CD) | Lossless padrão |
| `7` | FLAC Hi-Res até 24-bit/96 kHz | Hi-Res |
| `27` | FLAC Hi-Res até 24-bit/192 kHz | Máximo disponível |

```bash
qobuz-dl dl <link> --quality 27
qobuz-dl dl <link> --quality 6
```

A qualidade padrão fica na configuração (veja [[Configuração]]). Se o seu plano não inclui Hi-Res, o serviço entrega a maior qualidade do plano e o programa avisa.

## Pedida x entregue x real

- **Pedida**: o código que você escolheu (`--quality` ou configuração).
- **Entregue**: o que o Qobuz liberou para a sua conta naquele álbum. Um álbum gravado em 16/44.1 continua 16/44.1 mesmo pedindo `27`.
- **Real**: o que está de fato no arquivo baixado (formato, bit depth e sample rate lidos do áudio).

O qobuz-dl-ultra grava a qualidade real na tag `COMMENT` (veja [[Inspect-COMMENT-e-links]]) e mostra no resumo do download quando a entregue é menor que a pedida. Nada é reamostrado para fingir Hi-Res.

## Conferir antes de baixar

```bash
qobuz-dl inspect <link> --deep
```

O `inspect --deep` mostra a qualidade disponível por faixa sem baixar o álbum inteiro. Útil para decidir entre `6`, `7` e `27` e estimar o tamanho.

## Conferir depois de baixar

```bash
qobuz-dl inspect ~/Musica/Artista/Album/01\ -\ Faixa.flac
qobuz-dl library verify ~/Musica --deep
```

O inspect local lê o cabeçalho do áudio e a tag `COMMENT`; o `verify --deep` faz isso para a biblioteca e aponta arquivos abaixo da qualidade esperada ou corrompidos (veja [[Biblioteca-e-templates]]).

## Tamanhos aproximados

| Qualidade | Por minuto (aprox.) | Álbum de 45 min |
|---|---|---|
| MP3 320 | ~2,4 MB | ~110 MB |
| FLAC 16/44.1 | ~5–7 MB | ~250–320 MB |
| FLAC 24/96 | ~15–20 MB | ~700–900 MB |
| FLAC 24/192 | ~30–40 MB | ~1,4–1,8 GB |

FLAC é sem perdas e comprime conforme o conteúdo, então os valores variam. Para conexões lentas ou pouco espaço, `6` costuma ser o melhor equilíbrio; veja [[Desempenho-e-paralelismo]].

## Problemas de qualidade

- Álbum só em MP3 ou 16/44.1: é o que a gravadora entregou ao Qobuz; não há Hi-Res escondido.
- Qualidade menor que a do plano em tudo: confira o plano em `qobuz-dl account` (veja [[Login-e-conta]]) e a qualidade configurada.
- Faixas mistas no mesmo álbum: acontece quando parte do álbum foi remasterizada; o `inspect --deep` mostra faixa a faixa.
- Mais casos em [[Solução-de-problemas]].

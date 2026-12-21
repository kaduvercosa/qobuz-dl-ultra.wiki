# Desempenho e paralelismo

Baixar um álbum Hi-Res pode significar centenas de megabytes. O `qobuz-dl-ultra` baixa várias faixas ao mesmo tempo, retoma de onde parou e evita baixar de novo o que já está íntegro. Esta página explica como ajustar a velocidade sem sobrecarregar a rede, o disco ou a conta.

## Workers: downloads simultâneos

```bash
qobuz-dl dl <link> --workers 4
```

- `--workers N` define quantas faixas baixam em paralelo (padrão: `4`,
  configurável em [Configuração](Configuracao)).
- Mais workers ajudam em conexões rápidas e álbuns com muitas faixas.
- Workers demais podem saturar Wi-Fi, disco lento (HD mecânico,
  cartão SD) e gerar erros de limite de requisições.

Valores sugeridos:

| Cenário | Workers |
| --- | --- |
| Conexão lenta ou instável | `1`–`2` |
| Uso típico em banda larga | `4` |
| Fibra rápida + SSD | `6`–`8` |
| Raspberry Pi / Android / Termux | `2`–`3` |

## Retomada e verificação

- Downloads interrompidos são retomados com `--resume` (padrão ligado):
  o arquivo parcial é aproveitado em vez de recomeçar do zero.
- Faixas já baixadas e íntegras são puladas (`--skip-existing`), então
  repetir o mesmo comando é seguro e rápido.
- A integridade é conferida ao final de cada faixa; arquivo corrompido
  é baixado de novo automaticamente, com novas tentativas (`--retry`).

## Gargalos comuns

1. **Rede**: Hi-Res 24/192 gera arquivos grandes; a velocidade final é
   limitada pela sua conexão e pela rota até o servidor.
2. **Disco**: gravar muitas faixas em paralelo em HD mecânico ou cartão
   SD pode ser mais lento que baixar em sequência. Reduza os workers.
3. **Antivírus/indexadores**: em Windows, a varredura em tempo real da
   pasta de downloads pode atrasar a gravação das tags.
4. **Limite de requisições**: erros repetidos de "too many requests"
   indicam excesso de paralelismo; reduza os workers e aguarde alguns
   minutos (veja [Solução de problemas](Solucao-de-problemas)).

## Filas grandes

Para listas longas (playlists grandes, discografias), prefira a fila
persistente descrita em [Comandos](Comandos): ela sobrevive a
interrupções, permite pausar/retomar e mostra o progresso geral sem
manter o terminal aberto o tempo todo.

```bash
qobuz-dl queue add <link1> <link2> <link3>
qobuz-dl queue run --workers 4
```

## Medindo o resultado

Ao final, o resumo mostra faixas baixadas, puladas e com erro, além do
tempo total. Para estatísticas acumuladas da biblioteca, veja os
comandos `history` e `stats` em [Comandos](Comandos).

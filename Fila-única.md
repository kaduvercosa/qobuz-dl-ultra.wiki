# Fila única compartilhada

> **Estado: `master`, ainda não lançado** (conferido em 2026-12-24).
> Quem instala do PyPI recebe a **2.7.12**, com a fila anterior por
> programa/perfil; a fila única abaixo só chega na próxima versão
> publicada. Detalhe no repositório: `docs/IOS_ATALHO.md`.

Uma fila só para `udl`, Qobuz e Tidal. Adicionar, listar, repetir,
retry, limpar, remover e baixar enxergam exatamente os mesmos itens,
não importa se o comando veio do `udl`, do `qobuz-dl` ou do
`tidal-dl`. Não existe fila "do Qobuz" nem "do Tidal": existe a fila,
e cada item sabe qual programa é dono do link e com qual perfil foi
adicionado.

```bash
# Adicionar (Atalho rápido ou terminal) — qualquer porta aceita os dois links
qobuz-dl adicionar "LINK"                  # atalho de fila adicionar: confirma com o nome
python3 -m qobuz_dl adicionar "LINK"       # idem (apelido: add)
python3 -m qobuz_dl.fila adicionar "LINK"  # porta leve; link do Tidal entra igual
python3 -m tidal_dl.fila adicionar "LINK"  # link do Qobuz entra igual
udl fila adicionar "LINK"                  # idem qobuz-dl / tidal-dl fila

# Listar / repetir / limpar / remover — mesmo resultado nas três portas
qobuz-dl fila listar
qobuz-dl fila nome "LINK"       # [ QOBUZ · ÁLBUM ] Artista — Título (texto puro)
qobuz-dl fila repetir           # devolve os que falharam (não baixa)
qobuz-dl fila retry             # baixa de novo só o que faltou/falhou
qobuz-dl retry --atalho         # idem, Long Command (texto puro)
qobuz-dl retry 2                # só o 2º falho; --simular só lista
qobuz-dl fila limpar [tudo|pendentes|falhos]
qobuz-dl fila remover 2         # posição do listar (ou o link)

# Baixar (Long Command ou terminal) — qualquer consumidor esvazia tudo
qobuz-dl dl --atalho @fila      # baixa os Qobuz e delega os Tidal
tidal-dl dl --atalho @fila      # baixa os Tidal e delega os Qobuz
udl dl --atalho @fila
qobuz-dl fila baixar            # idem tidal-dl / udl fila baixar
```

## Como o consumidor trata link do outro programa

- A rodada segue a ordem global de chegada, Qobuz e Tidal
  intercalados, um link por vez; link adicionado durante a rodada,
  por qualquer porta, entra na mesma rodada. Um consumidor só por
  vez (marca `ativo` compartilhada); se outro já está rodando, o
  comando avisa e sai.
- `qobuz-dl adicionar LINK...` é exatamente o `fila adicionar`
  (mesma fila, confirmação em texto puro com o nome, sem login):
  flags de download depois do link ficam guardadas no item para o
  dono baixar com elas, `--perfil NOME` fica gravado no item e
  `--simular` mostra o que entraria sem gravar nem consultar o
  nome. `--help` antes do link mostra a ajuda; depois do link é
  flag guardada. Link inválido sai com código 2 sem devolver a URL
  crua (sem query/token).
- Link do próprio programa sem flags baixa nativamente; com flags
  guardadas delega ao dono (mesmo perfil) para aplicar o pedido, e
  link do outro programa é delegado ao dono em sessão externa.
  Programa dono não instalado: o item vai para falhos com a
  instrução de instalação e os demais seguem; `retry` depois de
  instalar resolve. Ctrl+C devolve o item à fila.
- O resultado devolvido ao Atalho é **só o resumo total da fila**,
  em texto puro (sem JSON, ANSI ou caixa), independente do tipo de
  conteúdo (faixa avulsa, álbum, playlist ou vídeo, sequencial ou
  paralelo, sucesso, parcial, falha ou retry): barra de progresso
  tqdm, aviso, erro e log intermediários não vazam para o texto
  final, e `--progress-json`/`--events -` também ficam fora
  (arquivo de eventos continua valendo). Erro fatal antes de haver
  resumo (login expirado, uso errado) continua sendo o resultado,
  em vez de resultado vazio; o resumo começa pelo status e pelos
  totais e segue com um bloco por tipo (`[ ÁLBUM ]`, `[ PLAYLIST ]`,
  `[ FAIXA ]`…). O aviso de demora não entra como linha nova: a
  espera aparece no batimento de até 32 caracteres (`Nova tentativa
  em 18 s`). O JSON do programa dono é canal interno capturado
  e é lido mesmo com código de saída 1. Álbum parcial (ex.: 12/13
  faixas) aparece como parcial, com nome, faixa que faltou e motivo
  curto — nunca só o ID nem `saiu com código 1`. O banner do iOS
  mostra telas de até **32 caracteres**, girando a cada 2,5 s com o
  progresso como tela principal: nome artista—título com corte no
  meio, etapa curta conhecida, faixa atual com % no sequencial e,
  no paralelo, agregado, em voo por fase e última pronta rotulada.
- **Nome por qualquer porta:** adicionar/listar/nome/remover e o
  resumo mostram `Artista — Título`, não só o ID, mesmo com o cache
  vazio e link sem trecho legível (`play.qobuz.com/album/<id>`): o
  ultra-core delega a consulta ao programa dono (prazo curto, nome
  real gravado no `nomes.json` compartilhado); sem rede/dono,
  tipo+id com `Sem o nome: <motivo curto>` em texto puro, sem
  travar nem inventar. `ULTRA_DL_FILA_REDE=0` desliga a consulta.

## Retry: baixar o que faltou/deu erro

Item parcial ou falho fica como falho. `qobuz-dl retry` (e
`fila retry`, `udl retry`) baixa de novo **só o que faltou/falhou**,
num passo só: só os falhos, na ordem original, um por vez,
delegando ao dono com o perfil/flags do item; pendentes não são
tocados e as faixas prontas são puladas sem rebaixar. Completou, o
item sai da fila; faltou de novo, continua falho com o que falta e
o motivo real. Sem falha nenhuma, o resultado é
`Nenhuma falha para repetir.`. `repetir` continua existindo para só
devolver os falhos para pendentes, sem baixar. Não confundir com
`qobuz-dl retry PASTA`, que repete faixas pendentes de álbuns já
baixados (`.report.json`) — ver [[Comandos]].

## Armazenamento e migração

A fila mora em `<config ultra-dl>/fila` (no a-Shell,
`Documents/.ultra-dl/fila`), um arquivo por item
(`.link`/`.andamento`/`.falhou`, com programa, perfil, flags,
tentativas, erro e nome aprendido), com a marca `ativo` e o cache
`nomes.json` compartilhados. `ULTRA_DL_FILA_DIR` muda o lugar para
os três de uma vez; as variáveis antigas por programa apontam para
o mesmo lugar. Perfil não cria fila separada: vai gravado no item.

Na primeira leitura, as filas antigas (udl, Qobuz e Tidal, perfis
inclusive) são fundidas na única, na ordem original de chegada,
preservando pendentes, falhos, flags, tentativas e perfis; link
repetido entra uma vez só e item em andamento órfão volta a
pendente. Nada some: as pastas antigas ficam como backup marcadas
como migradas, e item gravado depois por versão antiga é importado
na próxima leitura (idempotente, só sem consumidor ativo).

Um Atalho único serve aos dois serviços por qualquer porta: o
rápido adiciona com `python3 -m qobuz_dl.fila adicionar "LINK"`
(ou `python3 -m ultra_core adicionar "LINK"`) e o Long Command
baixa com `qobuz-dl dl --atalho @fila` (ou o `dl --atalho @fila` de
qualquer um dos programas). Ver também
[[Instalação-por-dispositivo]] e [[Orquestrador-udl]].

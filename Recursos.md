# Recursos do qobuz-dl-ultra

O qobuz-dl-ultra pesquisa, baixa e organiza áudio do Qobuz para uma biblioteca local. Requer conta com acesso ativo ao Qobuz. A ferramenta não é afiliada ao serviço.

## Áudio, metadados e encartes

Baixa faixas, álbuns, discografias, playlists e lançamentos de artistas ou gravadoras em MP3 320 ou FLAC Lossless/Hi-Res. A qualidade solicitada é um teto: se o fallback estiver ligado, pode ser entregue a melhor qualidade disponível. O programa informa a qualidade real do arquivo.

O pós-processamento pode gravar tags de faixa, álbum, artistas, compositores, ISRC/UPC, gravadora, créditos, campos de música clássica, ReplayGain, links e capas. Valores múltiplos podem ser divididos em tags individuais. Letras sincronizadas podem ser embutidas e/ou salvas em `.lrc`; encartes incluem tracklist, créditos e PDFs oficiais quando disponíveis. Os detalhes de metadados, capas e letras estão em [[Tags e capas]] e [[Letras]].

## Downloads retomáveis e controle de rede

Downloads repetidos aproveitam faixas já reconhecidas no banco ou na biblioteca. Operações interrompidas deixam estado e relatórios para retomar faixas pendentes; uma lista de URLs marca entradas concluídas como `[DONE]`. Há prévia com `--dry-run`, verificação de espaço, verificação de áudio com FFmpeg, concorrência configurável, limite de velocidade, pausa entre faixas, download dividido em partes quando suportado e fallback de qualidade. Falhas locais de armazenamento não são tratadas como falhas de rede nem mudam o destino; veja [[Configuração]] e [[Biblioteca]].

## Biblioteca, playlists e organização

A biblioteca mantém banco de downloads, catálogo local de favoritos e arquivos encontrados no disco. `sync-favorites`, `scan`, `library` e `artists` ajudam a descobrir itens novos ou faltantes, reconciliar pastas e revisar artistas seguidos. `sync-playlist` compara a playlist Qobuz com uma pasta local; importação aceita arquivos TXT/CSV/JSON e fontes públicas suportadas, e a exportação produz manifesto JSON. Playlists podem ser organizadas em uma pasta plana ou roteadas às pastas dos álbuns de origem.

Ferramentas retroativas incluem correção de tags/letras, inspeção técnica, reorganização com prévia e reversão, identificação/movimentação reversível de duplicatas, limpeza simulada de temporários, restauração de IDs e monitoramento de arquivos novos. Veja [[Biblioteca]], [[Comandos]] e [[Tags e capas]].

## Modelos de pastas e arquivos

`folder_format`, `track_format` e os formatos de fallback aceitam variáveis próprias para título, versão, artistas, número de faixa/disco, qualidade, formato, data e identificadores. Pastas podem ser aninhadas com `/`. Os conjuntos de variáveis e receitas estão em [[Templates]].

## Busca e operação interativa

`search` (aliases `interactive`, `i` e `fun`) permite pesquisar e selecionar álbuns, faixas, artistas, playlists e favoritos no terminal. Espaço marca itens para a fila; itens repetidos são eliminados e uma revisão permite remover escolhas antes de baixar. Os menus permitem voltar à categoria ou iniciar outra pesquisa. A interface adapta tabela/cartões à largura; `--ui` controla a densidade e `--layout`/`interactive_layout` escolhe tabela, cartão ou compacto. `lucky` baixa resultados sem abrir o seletor. `dl` também aceita lotes de URLs; listas podem incluir playlists do Last.fm, com correspondência aproximada e confirmação de resultados incertos, conforme [[Comandos]].

Antes de cada álbum, o programa estima o espaço disponível e interrompe com aviso se a biblioteca não couber. `--no-check-storage` desativa essa verificação. Metadados de leitura podem ser reutilizados por até 12 horas para reduzir chamadas repetidas; tokens, credenciais e URLs assinadas não entram no cache. `QOBUZ_DL_DISABLE_METADATA_CACHE=1` desativa o cache. Relatórios incrementais mantêm progresso por faixa e geram o relatório HTML ao final do álbum. Veja [[Configuração]] para variáveis e [[Biblioteca]] para recuperação.

## Integrações e ambientes

O programa oferece perfis isolados, proxy, limite de banda, atualização, autocompletar do shell, eventos JSON, hooks, webhooks, ntfy e pedidos de reescaneamento para servidores de música. O fluxo de Atalhos e a fila do a-Shell têm página própria. Há instalações por Python e Docker; a wiki documenta requisitos e configuração em [[Instalação]] e [[Docker]].

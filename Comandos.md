# Comandos

A ajuda incorporada é a referência da versão instalada: `qobuz-dl <comando> -h`. As opções globais `--perfil`, `--proxy`, `--quiet`, `--verbose`, `--no-color`, `--ui`, `--layout` e `--log-level` podem ser usadas com comandos aplicáveis. A referência completa mantida no repositório está em [`docs/COMANDOS.md`](https://github.com/kaduvercosa/qobuz-dl-ultra/blob/master/docs/COMANDOS.md).

## Download e busca

| Comando | Uso |
|---|---|
| `dl <URL ou arquivo>` | baixa álbuns, faixas, artistas, playlists ou uma lista de URLs |
| `search` (`interactive`, `i`, `fun`) | busca e seleciona resultados interativamente |
| `lucky <busca>` | escolhe resultado de busca sem abrir seletor |
| `sync-playlist` (`sp`) | sincroniza uma pasta com uma playlist do Qobuz |
| `fila [ação]` | mantém uma fila local: `adicionar`, `listar`, `nome`, `repetir`, `limpar`, `baixar` |
| `retry [PASTA]` | repete faixas que falharam ou foram puladas usando relatórios locais |

Uma lista de entrada de `dl` pode ter uma URL por linha. Use `--dry-run` para prévia; as entradas já concluídas recebem `[DONE]`. `--tag-only` reaplica tags a arquivos presentes sem baixar áudio.

## Qualidade, filtros e forma do download

Os códigos de qualidade aceitos são `5` (MP3 320), `6` (FLAC 16-bit/44,1 kHz), `7` (FLAC 24-bit até 96 kHz) e `27` (FLAC 24-bit acima de 96 kHz). São tetos de qualidade solicitada; quando `allow_quality_fallback` está ativo, uma faixa pode ser entregue em nível menor disponível. A interface e tags mostram a qualidade real do arquivo, não o teto escolhido. Use `--no-fallback` para pular quando a qualidade solicitada não estiver disponível.

| Opção | Efeito |
|---|---|
| `-q`, `--quality N` | nível de qualidade; valores aceitos: 5, 6, 7, 27 |
| `--since DATA`, `--before DATA` | restringe lançamentos por intervalo de datas; ano isolado representa o ano |
| `-b`, `--blacklist ARQUIVO` | pula itens cujo título/versão contenha literalmente um termo do arquivo (uma por linha; comparação sem distinção de caixa e em limites de palavra); linhas começadas por `#` são comentários |
| `--delay SEGUNDOS` | aguarda entre faixas; usa download sequencial |
| `--max-workers N` (`--concurrency`) | limite de downloads simultâneos; `1` é sequencial |
| `--adaptive-workers` | ajusta trabalhadores após falhas/bons downloads, sem exceder o máximo configurado |
| `--download-parts N` | divide o download de um arquivo em 1–4 conexões; se o servidor não aceitar, volta a uma conexão |
| `--segment-workers N` | define threads internas do fallback segmentado |
| `--no-pipeline` | desliga o pipeline que sobrepõe pós-processamento com os downloads seguintes |
| `--limit-rate TAXA` | limita a soma das velocidades de download, por exemplo `2M` |
| `--proxy URL` | usa proxy HTTP(S) ou SOCKS (para SOCKS, instale `httpx[socks]`) |
| `--no-check-storage` | desliga a verificação de espaço livre, ativa por padrão |
| `--verify-download` | verifica cada faixa com FFmpeg após baixar |
| `--no-progress` | desliga a barra de progresso do terminal |
| `--progress-json` | emite eventos de progresso em JSON por linha |
| `--playlist-as-albums` | encaminha faixas da playlist para as pastas dos álbuns de origem |
| `--multiple-disc-one-dir` | guarda discos múltiplos na pasta-base, em vez de subpastas de disco |
| `--continuous-track-numbers` | numera faixas de modo contínuo nas tags de álbuns multidisco |

Exemplo de blacklist:

```text
# versões que não quero
karaoke
tribute
```

```bash
qobuz-dl dl "<URL da discografia>" --blacklist blacklist.txt
```

## Saída e integração

`--progress-json` escreve eventos de progresso em JSON por linha; `--events ARQUIVO` grava eventos para integrações. `--on-complete`, `--on-error` e `--on-finish` executam comandos de shell. `--webhook`, `--ntfy` e `--rescan` integram notificações ou servidores de música. Consulte [`docs/EVENTOS_E_HOOKS.md`](https://github.com/kaduvercosa/qobuz-dl-ultra/blob/master/docs/EVENTOS_E_HOOKS.md) para formato, credenciais e limites; no a-Shell, comandos `--on-*` não rodam, pois o sistema não cria processos.

`--atalho` produz andamento para **Execute Long Command** do a-Shell; `--atalho-json` acrescenta uma linha JSON ao resumo e exige o primeiro modo. Veja [[iOS e a-Shell]].

## Biblioteca e manutenção

| Comando | Uso |
|---|---|
| `tags [PASTA]` | regrava tags e, quando validada, capa; aceita `--offline`, `--dry-run`, `--undo` |
| `lyrics [PASTA]` | completa letras/traduções; oferece simulação, `--force`, retomada e desfazer |
| `inspect [ARQUIVO ou PASTA]` | examina dados técnicos, tags, capas, letras e estado dos arquivos |
| `scan [PASTA]` | associa pastas locais ao catálogo |
| `library [ação]` | status, faltantes, histórico, revisão e reconciliação do catálogo |
| `sync-favorites` | sincroniza favoritos Qobuz com o catálogo e pode baixar novos/faltantes |
| `artists` | revisa artistas seguidos e lançamentos novos |
| `organize [PASTA]` (`rename`) | reaplica modelos de nomes a arquivos locais, com prévia e journal de reversão |
| `duplicates [PASTA]` | identifica cópias; `--mover` as move sem apagar |
| `cleanup [PASTA]` | simula limpeza de temporários abandonados; `--apagar` executa |
| `sync-db [PASTA]` (`--sync-db`) | restaura IDs locais no banco de downloads |
| `watch [PASTA]` (`--watch`) | monitora arquivos novos; requer extra `watch` |

Outros comandos incluem `import-playlist`, `export-playlist`, `stats`, `doctor`, `config`, `login`/`auth`, `logout`, `user`, `update` e `completion bash|zsh|fish`. Playlists externas aceitas pelo importador e requisitos específicos estão descritos no README e na ajuda do comando.

## Formatação de nomes e tags

`-ff`/`--folder-format` define pastas; `-tf`/`--track-format` define nomes de arquivos. As variáveis válidas dependem do modelo. Consulte [`docs/TEMPLATES.md`](https://github.com/kaduvercosa/qobuz-dl-ultra/blob/master/docs/TEMPLATES.md). Opções de metadados incluem `--multi-tags`, `--with-credits`, `--booklet-only`, `--no-lrc-files`, `--no-embed-lyrics`, `--no-replaygain-tag`, `--musicbrainz`, `--og-cover` e `--no-cover`; cada `--no-…-tag` desativa a tag correspondente. As opções do arquivo e de download são detalhadas em [[Configuração]], [[Tags e capas]] e [[Letras]].

## Importar e exportar playlists

`import-playlist` lê arquivos TXT, CSV e JSON exportados de serviços de música, ou links públicos do ListenBrainz, Deezer e TIDAL. Links privados não são importados. O matching usa ISRC quando disponível e pode pedir confirmação de correspondências incertas; `--auto` aceita automaticamente correspondências a partir do limiar documentado na ajuda. `--dry-run` mostra o resultado do matching sem baixar nem criar playlist no Qobuz. Para importar playlists TIDAL por link, configure seu próprio Client ID e faça `qobuz-dl tidal-login`; o acesso é de leitura. Spotify, Apple Music e YouTube Music não são importados por link: exporte a playlist a CSV/JSON e importe o arquivo.

`export-playlist URL --output arquivo.json` salva um manifesto de metadados de uma playlist Qobuz; use `--force` para substituir destino existente. Esse manifesto pode ser importado pelo tidal-dl-ultra.

```bash
qobuz-dl import-playlist --dry-run lista.csv
qobuz-dl import-playlist --dry-run "<link público>"
qobuz-dl tidal-login
qobuz-dl export-playlist "<URL de playlist Qobuz>" --output mix.ultra.json
```

## Modo interativo

A busca `qobuz-dl search` abre um seletor; Espaço marca resultados. `--ui` controla a densidade e `--layout`/`interactive_layout` define tabela, cartões ou compacto. Veja [`docs/MODO_INTERATIVO.md`](https://github.com/kaduvercosa/qobuz-dl-ultra/blob/master/docs/MODO_INTERATIVO.md).

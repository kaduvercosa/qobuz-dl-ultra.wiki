# Comandos

`qobuz-dl <comando> --help` mostra as opções de cada um (mesmos painéis da
home — veja [[Home-e-terminal]]). Sem comando, abre a tela inicial ou o
assistente de primeira configuração, conforme o estado do config.
Referência completa gerada do parser: `docs/COMANDOS.md` no repositório.

## Baixar e buscar

| Comando | Atalhos | O que faz |
| :--- | :--- | :--- |
| `dl <URL_OU_ARQUIVO>` | | Baixa álbum, faixa, artista, gravadora ou playlist; aceita arquivo de texto com URLs (`@lista.txt`/`@fila`) |
| `search` | `interactive`, `i`, `fun` | Busca interativa de faixas/álbuns e baixa na hora |
| `lucky <BUSCA>` | | Baixa os N primeiros resultados da busca, sem URL |
| `inspect [ARQUIVO_OU_PASTA]` | | Inspeciona arquivo/pasta local — veja [[Inspect-COMMENT-e-links]] |
| `retry [PASTA]` | | Sem pasta: baixa de novo só o que faltou/falhou da fila única (publicado; `--simular`, `retry N`); com pasta: repete faixas puladas/falhadas de álbuns já baixados (`.report.json`) — [[Fila-única]] |
| `adicionar LINK...` (`add`) | | Atalho exato de `fila adicionar` na fila única compartilhada, confirma com o nome (publicado no PyPI; 2.8.1 atual) — [[Fila-única]] |
| `fila` | | Fila única compartilhada `udl`/Qobuz/Tidal (publicado no PyPI; 2.8.1 atual): adicionar, listar, nome, repetir, retry, limpar, remover, baixar — [[Fila-única]]; na 2.7.12 publicada, fila por programa/perfil |
| `watch [PASTA]` | | Observa a pasta e injeta letras em arquivos novos (extra `watch`; o mesmo que `--watch`) |

Uma lista de entrada do `dl` tem uma URL por linha; entradas concluídas
recebem `[DONE]` e são ignoradas na execução seguinte (retomar lote
interrompido). `--dry-run` pré-visualiza sem gravar; `--tag-only` reaplica
tags a arquivos presentes sem baixar áudio. Listas também aceitam
playlists do Last.fm, localizadas no Qobuz por correspondência aproximada,
com confirmação dos resultados incertos.

### Filtros e forma do download (`dl`/`search`/`lucky`)

| Opção | Efeito |
| :--- | :--- |
| `-q`, `--quality N` | Nível pedido: 5, 6, 7 ou 27 (teto; a entregue é a real — [[Qualidade-real]]) |
| `--since DATA`, `--before DATA` | Restringe lançamentos ao intervalo; ano isolado representa o ano |
| `-b`, `--blacklist ARQUIVO` | Pula itens cujo título/versão contenha um termo do arquivo (um por linha, literal, sem distinção de caixa, em limites de palavra; `#` comenta) |
| `--delay SEGUNDOS` | Espera entre faixas; usa download sequencial |
| `--max-workers N` (`--concurrency`) | Downloads simultâneos; `1` é sequencial |
| `--adaptive-workers` | Ajusta trabalhadores após falhas/bons downloads, sem passar do máximo |
| `--download-parts N` | 1–4 conexões por arquivo; se o servidor não aceitar, volta a uma |
| `--segment-workers N` | Threads internas do fallback segmentado |
| `--no-pipeline` | Desliga a sobreposição de pós-processamento com os próximos downloads |
| `--limit-rate TAXA` | Limita a soma das velocidades (ex.: `2M`) |
| `--proxy URL` | Proxy HTTP(S) ou SOCKS (`socks5://` funciona sem instalar nada a mais) |
| `--no-check-storage` | Desliga a checagem de espaço livre (ativa por padrão; antes de cada álbum o programa estima o espaço e interrompe com aviso se não couber) |
| `--verify-download` | Verifica/decodeia cada faixa com FFmpeg após baixar |
| `--no-progress` / `--progress-json` | Sem barra de progresso / eventos de progresso em JSON por linha |
| `--playlist-as-albums` | Faixas da playlist vão para as pastas dos álbuns de origem (sem isso, playlist pode ficar em pasta plana) |
| `--multiple-disc-one-dir` | Discos múltiplos na pasta-base, sem subpastas de disco |
| `--continuous-track-numbers` | Numeração contínua nas tags de álbuns multidisco (campos de disco mantidos) |

Exemplo de blacklist (`# versões que não quero`, depois `karaoke`,
`tribute`, um termo por linha):
`qobuz-dl dl "<URL da discografia>" --blacklist blacklist.txt`.

### Busca interativa

`search` seleciona álbuns, faixas, artistas, playlists e favoritos no
terminal: Espaço marca itens para a fila, repetidos são eliminados e uma
revisão permite remover escolhas antes de baixar; os menus voltam à
categoria ou iniciam outra pesquisa. `--ui` controla a densidade e
`--layout`/`interactive_layout` escolhe tabela, cartões ou compacto,
adaptados à largura. `lucky` baixa sem abrir o seletor. Detalhe:
`docs/MODO_INTERATIVO.md`. Para buscar o mesmo lançamento nos dois
catálogo pela plataforma escolhida, use `udl search` (pergunta Qobuz, Tidal ou Ambos) ou `udl comparar` nos dois
do orquestrador — veja [[Orquestrador-udl]]. Metadados de leitura podem ser reutilizados por
até 12 horas para reduzir chamadas repetidas (tokens, credenciais e URLs
assinadas não entram no cache); `QOBUZ_DL_DISABLE_METADATA_CACHE=1`
desativa. Relatórios incrementais mantêm progresso por faixa e geram o
relatório HTML ao fim do álbum.

## Conta e configuração

| Comando | Atalhos | O que faz |
| :--- | :--- | :--- |
| `auth` | `login`, `user`, `account`, `profile`, `me`, `info` | Conta/assinatura; `login` entra por OAuth, `login --manual` por e-mail + token — veja [[Login-e-conta]] |
| `logout` | | Apaga o login salvo neste aparelho |
| `tidal-login` / `tidal-logout` | | Sessão Tidal só leitura para os recursos cruzados |
| `config` | `cfg` | `show` (padrão), `path`, `get CHAVE`, `set CHAVE VALOR`, `reset`, `completar`, `perfis`, `preferencias`, `backup` (sem segredos, sem sobrescrever) — veja [[Configuração]] |
| `doctor` | `check` | Diagnóstico de ambiente/config/bancos (`--fix`, `--json`) |
| `update` | `upgrade` | Confere o PyPI e atualiza pelo jeito certo (pip, pipx, Docker, a-Shell); `--check` só confere |
| `completion bash\|zsh\|fish\|powershell\|pwsh` | | Autocompletar do shell (o shell é obrigatório) |

## Biblioteca e manutenção

| Comando | Atalhos | O que faz |
| :--- | :--- | :--- |
| `tags [PASTA]` | | Regrava tags/capas (`--report`, `--offline`, `--limit`, ReplayGain) |
| `lyrics [PASTA]` | | Letras/traduções retroativas (`--force`, `--limit`) |
| `scan [PASTA]` | `library-scan` | Casa a pasta com o catálogo e grava sentinelas |
| `library` | `lib` | Catálogo local; `library review` audita sem alterar; `library exportar-favoritos` exporta os favoritos em JSON, sem rede |
| `organize [PASTA]` | `rename` | Reaplica templates sem rede (`--dry-run`, `--undo`); reorganiza as pastas existentes para a pasta só com o artista principal |
| `artists` | `artist-review` | Checklist/revisão de artistas seguidos |
| `stats` | | Estatísticas da biblioteca e dos downloads |
| `duplicates [PASTA]` | `dups` | Duplicadas (`--mover`/`--desfazer`, `--por-isrc`, `--versoes`) |
| `cleanup [PASTA]` | `clean` | Temporários e pastas vazias (simula; `--apagar` remove) |
| `sync-db [PASTA]` | | Restaura IDs já baixados no banco (o mesmo que `--sync-db`) |
| `sync-favorites` | `sf` | Favoritos da conta × catálogo local |
| `sync-playlist <URL>` | `sp` | Pasta local × playlist do Qobuz |
| `import-playlist` / `export-playlist` | `ip` / — | Importa (ListenBrainz/Deezer/TIDAL/arquivo) / exporta manifesto JSON |

### Importar e exportar playlists

`import-playlist` lê arquivos TXT/CSV/JSON exportados de serviços de
música ou links **públicos** do ListenBrainz, Deezer e TIDAL (links
privados não são importados). O matching usa ISRC quando disponível e pode
pedir confirmação de correspondências incertas; `--auto` aceita
automaticamente a partir do limiar da ajuda do comando e `--dry-run`
mostra o matching sem baixar nem criar playlist no Qobuz. Playlist TIDAL
por link exige seu próprio Client ID configurado e `qobuz-dl tidal-login`
(acesso de leitura). Spotify, Apple Music e YouTube Music não são
importados por link: exporte a playlist a CSV/JSON e importe o arquivo.
`export-playlist URL --output arquivo.json` salva um manifesto de
metadados da playlist Qobuz (`--force` substitui destino existente); o
manifesto pode ser importado pelo tidal-dl-ultra.

```bash
qobuz-dl import-playlist --dry-run lista.csv
qobuz-dl import-playlist --dry-run "<link público>"
qobuz-dl export-playlist "<URL de playlist Qobuz>" --output mix.ultra.json
```

Opções de nomes/tags nos downloads: `-ff`/`--folder-format`,
`-tf`/`--track-format` (variáveis em [[Biblioteca-e-templates]]);
`--multi-tags`, `--with-credits`, `--booklet-only` (arte, encarte e PDFs
de goodies sem áudio), `--no-lrc-files`, `--no-embed-lyrics`,
`--no-replaygain-tag`, `--musicbrainz`, `--og-cover`, `--no-cover` e cada
`--no-…-tag` desligando a tag correspondente.

Detalhe da manutenção em [[Biblioteca-e-templates]].

## Flags globais

Valem antes do comando (`qobuz-dl -v stats`) e, as de saída, também depois:
`--version`, `-r`/`--reset` (cria/reseta o config), `-p`/`--purge` (apaga o
banco de IDs), `--sync-db PASTA`, `--find-duplicates PASTA` (fingerprint,
extra `duplicates` + `fpcalc`), `--watch PASTA`, `-sc`/`--show-config`,
`-v`/`--verbose`, `--quiet` (na master, também sem barra de progresso), `--no-color` (respeita `NO_COLOR`), `--ui`,
`--layout` (também `--interactive-layout`), `--log-level`,
`--perfil NOME` (também `--profile`), `--proxy URL`. Nos downloads,
`--max-workers` também responde por `--concurrency`.

## Códigos de saída

`0` deu certo · `1` falhou no todo ou em parte · `2` uso errado
(argumento obrigatório ausente ou ação inválida) · `10` `update --check`
encontrou versão mais nova (resultado de verificação) · `130` Ctrl+C ·
`143` SIGTERM (mesma limpeza do Ctrl+C).
Condições próprias: `doctor` retorna `1` se uma verificação FAIL;
`fila baixar` retorna `1` se algum link falhar ou a fila estiver ocupada.
O contrato da versão instalada está em `qobuz-dl <comando> -h`.

## Novidades da 2.7.12 (publicadas)

A fatia cross-platform entrou na **2.7.12 publicada** (veja
[[Estado-master-e-PyPI]] e [[Cross-platform]]): `dl --notificar`
(notificação de fim, opt-in; ou `notificar = true`), `dl --abrir-pasta`
(Explorer/Finder/`xdg-open`), `completion powershell`/`pwsh`,
`hooks exemplos` (PowerShell/CMD/bash/Termux, dados em variáveis
`QOBUZ_DL_*`), `config backup` (sem segredos, sem sobrescrever),
`library exportar-favoritos` (JSON, sem rede) e `doctor` expandido
(dispositivo, destino padrão, terminal, Termux, versão do ultra-core).

Também na 2.7.12: `--lyrics-auto-translation` liga a tradução
automática de letras só nesta execução (padrão desligada; config
`lyrics_auto_translation`, vale também no retroativo `lyrics` e no
`watch`) — só entra sem tradução humana e o `COMMENT` marca
`tradução automática`.

Regras que valem em tudo: a qualidade mostrada é a **real do conteúdo**
([[Qualidade-real]]) e valor existente nunca é apagado com vazio — só
substituído por valor novo.

## Novidades da master (ainda não lançadas; PyPI na 2.8.1)

- **Aviso de demora:** nenhuma espera fica muda (linha viva aos 5 s,
  espera conhecida de 4 s ou mais imediata com contagem, permanente
  `[!]` aos 30 s e no máximo uma por minuto, agregado no paralelo);
  `--quiet` cala até 60 s e `QOBUZ_DL_DEMORA=off|quiet|json` desliga/
  ajusta. Detalhe em [[Home-e-terminal]].
- **`--atalho` devolve só o resumo total da fila** em texto puro, sem
  barra/aviso/log intermediário (o progresso ao vivo é o banner de até
  32 caracteres); `--atalho-json` continua acrescentando a linha JSON
  ao resumo. Veja [[Fila-única]].
- **`--quiet` sem barra de progresso** (só avisos e erros), bom para
  cron/scripts.

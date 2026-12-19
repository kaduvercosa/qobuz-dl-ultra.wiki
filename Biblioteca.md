# Biblioteca

O projeto mantém um banco local de downloads e um catálogo `library.db` para acompanhar favoritos, arquivos encontrados no disco e itens que faltam. O banco, a pasta e os journals são locais ao perfil ativo; eles não são uma sincronização remota entre instalações.

## Downloads repetidos, integridade e retomada

- O programa confere o índice local e a biblioteca antes de baixar; arquivos encontrados pela identidade Qobuz/qualidade adequada podem ser reutilizados.
- Álbuns em execução usam estados `[IN PROGRESS]` e `[INCOMPLETE]`. Se houver interrupção ou faixa pendente, a nova tentativa reaproveita a pasta e tenta o que falta.
- O áudio é gravado em arquivo temporário antes de receber o nome final. Transferências HTTP podem retomar dados quando o servidor e a resposta permitem.
- Relatórios por álbum registram falhas e faixas puladas; `qobuz-dl retry [PASTA]` tenta de novo itens pendentes.
- `--verify-download` verifica/decodeia cada faixa com FFmpeg. A checagem de espaço livre é ativada por padrão; `--no-check-storage` a desativa.
- As sentinelas `.streamrip.json` registram estado do álbum para reconciliação com o catálogo.

## Catálogo, scan e favoritos

```bash
qobuz-dl sync-favorites
qobuz-dl sync-favorites --download-new
qobuz-dl sync-favorites --download-missing --limit 20 -y
qobuz-dl scan "~/Music"
qobuz-dl scan --dry-run --json relatorio.json
qobuz-dl library
qobuz-dl library missing
qobuz-dl library history
qobuz-dl library reconcile "~/Music" --dry-run
qobuz-dl artists
```

`sync-favorites` consulta favoritos da conta e compara com o catálogo. `--download-new` limita downloads aos novos desde a sincronização; `--download-missing` pede todos os favoritos ainda não completos no disco. `scan` pode associar pastas por ID de álbum, UPC, nome e correspondência aproximada; dúvidas podem ser revisadas. `--dry-run` não grava alterações. `library review [PASTA]` faz auditoria local somente leitura; `--report` salva relatório HTML/CSV, `--json` produz JSON, `--duplicates` inclui análise de duplicatas e `--catalog` compara sentinelas com o catálogo. Comandos mutáveis `library reset-stuck` e `library unmark ID` destravam ou desmarcam registros.

## Playlists, organização e arquivos antigos

```bash
qobuz-dl sp "<URL da playlist>" -d "~/Music/Playlist"
qobuz-dl organize --dry-run --show-files "~/Music"
qobuz-dl organize "~/Music"
qobuz-dl organize --undo-list
qobuz-dl organize --undo
qobuz-dl sync-db "~/Music"
```

`sync-playlist` compara a playlist do Qobuz com a pasta local e reconcilia diferenças. `organize` reaplica formatos de pasta/arquivo usando tags locais, sem consultar a API. A prévia é somente leitura. A execução registra movimentos em journal para `--undo`; destinos que já existem não são sobrescritos. Playlists ficam fora da organização por padrão; `--include-playlists` as inclui. O journal não substitui um backup independente.

`sync-db` (também `--sync-db`) reconstrói no banco de downloads IDs que podem ser extraídos dos arquivos locais. `duplicates` identifica arquivos duplicados; `--por-isrc` agrupa gravações com mesmo ISRC e `--versoes` apenas informa versões que não devem ser tratadas como duplicatas idênticas. `--mover` move cópias excedentes para `_duplicatas` sem apagar; `--desfazer` usa o registro de movimentos. `cleanup` simula a remoção de temporários antigos e pastas vazias; só apaga com `--apagar`. A busca por fingerprint usa `--find-duplicates` e requer extra `duplicates` mais `fpcalc`.

## Journals de tags e letras

Os comandos `tags` e `lyrics` mantêm estado de progresso para retomar trabalhos grandes. `--resume` prossegue uma execução interrompida; `--incremental` ignora arquivos já processados que não mudaram. `--dry-run` não grava o progresso da execução. `--undo-list` lista journals, e `--undo` restaura a execução mais recente ou identificada. Se um arquivo tiver sido modificado após a execução, a reversão segura o preserva; `--undo-force` força a restauração. Veja [[Tags e capas]] e [[Letras]].

## Outras ferramentas de biblioteca

- `qobuz-dl inspect ARQUIVO` mostra dados técnicos, tags, capas, letras, links e diagnóstico; pode abrir links com `--abrir`.
- `qobuz-dl stats` resume o banco local.
- `qobuz-dl watch PASTA` injeta letras em arquivos novos e requer o extra `watch`.
- `qobuz-dl dl URL --playlist-as-albums` organiza faixas de playlist nas pastas de seus álbuns de origem.

A opção `--no-db` ignora o banco no download. `--purge` apaga o banco de IDs baixados; use conscientemente, pois elimina o histórico local de deduplicação. A referência detalhada está em [`docs/BIBLIOTECA.md`](https://github.com/kaduvercosa/qobuz-dl-ultra/blob/master/docs/BIBLIOTECA.md).

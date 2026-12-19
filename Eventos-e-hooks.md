# Eventos e hooks

Eventos e integrações ficam desligados por padrão. Aplicam-se aos comandos que baixam, como `dl`, `lucky`, `search`, `sync-playlist`, `import-playlist`, `sync-favorites` e `retry`. Comandos de manutenção como `tags` e `stats` não disparam hooks.

## Canais de saída

```bash
# JSON progressivo de faixas no stdout
qobuz-dl dl "URL" --progress-json

# Eventos de faixas, lançamentos e sessão em NDJSON
qobuz-dl dl "URL" --events eventos.ndjson

# Use stderr quando o stdout for destinado a outro consumidor
qobuz-dl dl "URL" --events -
```

`--progress-json` emite mudanças de estado de faixas no stdout e pode se misturar à saída visual. `--events` é um canal separado, grava em modo append no arquivo indicado (ou no stderr com `-`) e também alimenta os hooks. Se abrir ou gravar o arquivo falhar, a emissão de eventos é desativada com aviso; o download continua.

Cada linha de eventos é um objeto JSON independente. O esquema atual usa `v: 1`, `ts` em ISO 8601 UTC e `evento`. Campos adicionais podem surgir dentro da mesma versão; uma mudança de significado requer nova versão.

| Evento | Quando | Campos principais |
|---|---|---|
| `sessao_iniciada` | começo do comando | `comando`, `versao` |
| `lancamento_iniciado` | primeira vez que uma pasta é processada | `pasta`, `tipo`, `titulo`, `artista`, `id`, `faixas` |
| `faixa` | cada faixa muda de estado | `pasta`, `numero`, `id`, `titulo`, `artista`, `situacao`, `motivo`, `nova` |
| `lancamento_concluido` | conclusão de álbum, faixa ou playlist | `pasta`, `tipo`, `titulo`, `artista`, `id`, `url`, `completo`, `resumo`, `faixas_novas`, `qualidade` |
| `sessao_concluida` | fim da execução | `ok`, `interrompida`, `duracao_s`, `lancamentos`, `lancamentos_incompletos`, `faixas_novas`, `faixas_falhas`, `faixas_puladas` |

Em `faixa`, `situacao` é `concluido`, `pulada` ou `falha`. `nova` só é verdadeiro para áudio baixado nessa execução; arquivo preexistente pode aparecer como concluído com `nova: false`. `resumo` agrega `total`, `concluidas`, `puladas`, `falhas` e `pendentes`. No início, os caminhos podem incluir `[IN PROGRESS]`; ao final, o prefixo pode desaparecer ou mudar para `[INCOMPLETE]`. Para correlacionar, use o ID do lançamento e ignore esses prefixos.

## Hooks de comando

```bash
qobuz-dl dl "URL" --on-complete 'notify-send "$QOBUZ_DL_ARTISTA" "$QOBUZ_DL_TITULO"'
qobuz-dl dl "URL" --on-error 'echo "$QOBUZ_DL_JSON" >> ~/falhas.jsonl'
qobuz-dl dl "URL" --on-finish 'echo "$QOBUZ_DL_FAIXAS_NOVAS" >> ~/novas.txt'
```

`--on-complete` roda uma vez para cada lançamento completo; `--on-error` roda para lançamento incompleto; `--on-finish` roda uma vez ao final quando algum lançamento foi processado. O comando executa no shell, sequencialmente, dentro da pasta do lançamento quando disponível. O objeto do evento completo também é enviado pelo stdin.

As variáveis de ambiente disponíveis incluem `QOBUZ_DL_EVENTO`, `QOBUZ_DL_TITULO`, `QOBUZ_DL_ARTISTA`, `QOBUZ_DL_PASTA`, `QOBUZ_DL_ID`, `QOBUZ_DL_URL`, `QOBUZ_DL_TIPO`, `QOBUZ_DL_COMPLETO`, `QOBUZ_DL_QUALIDADE`, `QOBUZ_DL_FAIXAS_TOTAL`, `QOBUZ_DL_FAIXAS_OK`, `QOBUZ_DL_FAIXAS_FALHAS`, `QOBUZ_DL_FAIXAS_PULADAS`, `QOBUZ_DL_FAIXAS_NOVAS` e `QOBUZ_DL_JSON`. Variáveis de sessão como `QOBUZ_DL_OK`, `QOBUZ_DL_LANCAMENTOS` e `QOBUZ_DL_DURACAO_S` são preenchidas no fim.

Use variáveis entre aspas em vez de interpolar títulos no texto do comando. Isso mantém dados como aspas, ponto e vírgula ou `$(...)` fora do código shell. Hooks são comandos locais com os privilégios do usuário: configure apenas comandos confiáveis. Cada comando tem prazo padrão de 60 segundos; timeout ou retorno diferente de zero gera aviso e não interrompe o download. No a-Shell, `--on-*` não funciona porque o iOS não permite criar processos.

## Webhook, ntfy e reescaneamento

`--webhook URL` envia eventos por POST com `Content-Type: application/json`. Por padrão, envia `lancamento_concluido` e `sessao_concluida`; configure `webhook_events` para outros tipos. `faixa` produz uma requisição por faixa, portanto escolha esse evento sabendo do volume. Para autenticar o receptor, defina `webhook_secret`: o corpo bruto é assinado com HMAC-SHA256 e enviado no cabeçalho `X-Qobuz-DL-Signature: sha256=<hex>`.

`--ntfy topico` publica em `ntfy.sh`; também aceita URL completa de servidor próprio. `ntfy_token` autentica tópicos privados. Por padrão, a notificação é enviada no fim da sessão; `ntfy_events` permite selecionar outros eventos. Uma sessão com falhas usa prioridade maior e a tag `warning`.

`--rescan navidrome,plex,jellyfin` solicita uma varredura uma vez ao fim da sessão e apenas quando houve faixa nova. `subsonic` também é aceito e cobre Navidrome, Gonic e servidores compatíveis. Configurações: `subsonic_url`, `subsonic_user`, `subsonic_password`; `plex_url`, `plex_token`, `plex_section`; `jellyfin_url`, `jellyfin_api_key`. Cada servidor falha isoladamente e a URL com token não é impressa. Roon e Emby não são opções suportadas por `--rescan`.

## Configuração e proteção de segredos

As mesmas opções podem ser configuradas em `config.ini` ou por variáveis `QOBUZ_DL_...`. Precedência: flag, ambiente, configuração. As chaves incluem `events_file`, `on_complete`, `on_error`, `on_finish`, `hook_timeout`, `hook_http_timeout`, `webhook_url`, `webhook_secret`, `webhook_events`, `ntfy`, `ntfy_token`, `ntfy_events`, `rescan` e credenciais dos servidores. O timeout HTTP padrão é 10 segundos. O timeout de hooks aceita de 1 a 600 segundos.

URLs de webhook e tópicos ntfy podem funcionar como credenciais. Trate também tokens e senhas de ntfy, Subsonic, Plex e Jellyfin como segredos. `config set` recusa essas chaves e a exibição de configuração as mascara; grave-as diretamente no INI protegido ou use variáveis de ambiente. Prefira ambiente/arquivo protegido em vez de flags que podem ficar visíveis na lista de processos. Em Docker, configure segredos sem publicá-los no repositório e proteja o volume de configuração.

Falhas de hooks, webhooks e notificações geram avisos, não cancelam downloads. Ctrl+C grava `sessao_concluida` com `interrompida: true`, sem iniciar novas chamadas de rede ou hooks. Se nenhum lançamento foi processado, não há hook de fim, rescan, webhook ou ntfy de sessão.

Para opções e nomes de configuração atualizados, consulte também [a referência de eventos do repositório](https://github.com/kaduvercosa/qobuz-dl-ultra/blob/master/docs/EVENTOS_E_HOOKS.md) e [[Configuração]].

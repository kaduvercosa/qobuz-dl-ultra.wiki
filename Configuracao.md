# Configuração

Primeira execução abre o assistente em 6 etapas (1 cor de destaque, já
aplicada e gravada; 2 login embutido — OAuth, e-mail + token ou pular,
com validação e tentar de novo/trocar; 3 pasta validada; 4 qualidade
5/6/7/27; 5 nomes de pasta/faixa com exemplo; 6 preferências), com resumo
e confirmação antes de salvar. Enter aceita o sugerido; interromper
(Ctrl+C/EOF) sai limpo com 130 e retoma de onde parou. Para refazer:
`qobuz-dl -r` (parte dos valores atuais e reconhece o login existente).

## Ver e editar sem abrir editor

```bash
qobuz-dl config            # show: painel CONFIG (credenciais ocultas)
qobuz-dl config path       # onde fica o config.ini
qobuz-dl config get quality
qobuz-dl config set accent_color red   # painel Antes/Agora reais
qobuz-dl config preferencias           # menu das mais usadas (q descarta)
qobuz-dl config completar              # acrescenta opções que faltam
qobuz-dl config reset                  # recria com todas as opções
qobuz-dl config perfis
```

O `Antes` do `config set` é o valor efetivo que o programa usava
(inclusive vindo de chave antiga migrada, invertida quando a polaridade
mudou, ou da seção `[DEFAULT]`); sem valor no arquivo, mostra o padrão
(`3 (padrão)`) ou `(nova)`. Credenciais e chaves de hooks não passam pelo
`config set`. Exemplo comentado completo: `docs/config.example.ini` (não
copie por cima do seu `config.ini`; copie só as linhas que quiser).

Precedência: flag da linha de comando > variável de ambiente (hooks e
algumas chaves, ex.: `QOBUZ_DL_PROXY`, `QOBUZ_DL_LIMIT_RATE`,
`QOBUZ_DL_PROFILE`) > `config.ini` > padrão do programa.

## Chaves principais

Nomes canônicos (compartilhados com o tidal-dl-ultra) e antigos valem os
dois — nenhum `config.ini` precisa mudar: `quality`=`default_quality`,
`directory`=`default_folder`, `allow_quality_fallback` (inverso de
`no_fallback`), `save_lrc`, `lyrics`, `save_cover_file` (inverso de
`no_cover`).

| Chave | Padrão | O que faz |
| :--- | :--- | :--- |
| `directory` | pelo assistente (`~/Qobuz Downloads`) | Pasta base dos downloads; `~` e absoluto valem; vazio/`/` é recusado |
| `quality` | pelo assistente (`-q` sem config: 27) | Qualidade pedida: 5 MP3 320, 6 FLAC 16/44,1, 7 FLAC 24 ≤96 kHz, 27 FLAC 24 >96 kHz — a entregue é a real ([[Qualidade-real]]) |
| `allow_quality_fallback` | ligado | Aceitar qualidade menor quando a pedida não existe (`false`/`--no-fallback` pula) |
| `max_workers` | `3` (teto 16) | Faixas em paralelo no lote (1 = sequencial) |
| `download_parts` | `1` (teto 4) | Conexões por arquivo grande (Range), no orçamento de 16 |
| `segment_workers` | `0` = automático | Workers de segmento por faixa |
| `pipeline` | ligado | Pós-processamento sobreposto ao próximo download (`--no-pipeline` desliga) |
| `adaptive_workers` | desligado | Teto que cai/sobe (AIMD) até `max_workers` |
| `limit_rate` | vazio | Limite total de banda (`500k`, `2M`, `1.5MiB/s`; 0 desliga) |
| `requests_per_minute` | `480` | Ritmo máximo de chamadas à API (8/s) |
| `delay` | — | Espera entre faixas, em segundos (`--delay` manda) |
| `accent_color` | azul-aço | Cor de destaque: nome (`red`, `vermelho`, `azul`…) ou `R;G;B`; `config set` grava a forma canônica |
| `folder_format` / `track_format` | ver [[Biblioteca-e-templates]] | Templates de pasta/arquivo |
| `interactive_layout` | `auto` | `auto`, `cartao`, `compacto` ou `tabela` |
| `disable_keyring` | `false` (a-Shell: `true`) | Token em `credentials.json` 0600 em vez do keyring |
| `proxy` | vazio | Proxy de todas as conexões (`http(s)://`, `socks5://`) |

O token **nunca** fica no `config.ini` (keyring ou `credentials.json`
0600) — veja [[Login-e-conta]]. Na home/ajuda, só comandos e rótulos
antes de `:` levam a cor de destaque; explicações na cor padrão.
`accent_color` inválida não bloqueia: vale a padrão, com aviso e WARN no
`doctor`.

## iOS/a-Shell

Caminhos ficam dentro de `Documents`: `~/...` e absoluto do container sem
`/Documents` resolvem para `~/Documents` preservando subpastas. Se o
a-Shell trocar de container e o `directory` apontar para o UUID antigo
com sufixo `Documents/...`, o programa regrava uma vez como
`~/Documents/...`, preservando comentários e ordem; destino externo
realmente indisponível (iCloud/Arquivos) é preservado sem regravar, e
`--dry-run`/consultas não gravam nada. `doctor --fix` também aplica.
Destino inacessível na hora de baixar usa o default canônico só naquela
operação, sem alterar o arquivo — veja [[Solucao-de-problemas]].

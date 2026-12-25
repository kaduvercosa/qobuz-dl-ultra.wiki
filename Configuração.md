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
| `disable_keyring` | `false` (a-Shell: `true`) | Token em `credentials.json` 0600 em vez do keyring (o `keyring` é extra opcional desde a 2.7.12; sem ele, arquivo 0600 com aviso) |
| `proxy` | vazio | Proxy de todas as conexões (`http(s)://`, `socks5://` sem instalar nada a mais) |
| `lyrics_auto_translation` | `false` | Tradução automática de letras (opt-in, 2.7.12): ligada, envia as linhas ao Google Tradutor web e só entra sem tradução humana; `COMMENT` marca `tradução automática` |
| `lyrics_format` | `lrc` | Formato da letra (2.8.3): `lrc`, `ttml` ou `ambos` |
| `lyrics_location` | `embutida` | Onde gravar a letra (2.8.3): `embutida`, `arquivo` ou `ambos`; padrão `lrc` + `embutida`, original e tradução no mesmo timestamp |
| `lyrics_word_sync` | `false` | Sincronia por palavra no LRC principal; independente do TTML, que preserva tempos por palavra quando a fonte traz |
| `notificar` | `false` | Notificação de fim de download (opt-in; ou `dl --notificar`) |

O token **nunca** fica no `config.ini` (keyring ou `credentials.json`
0600) — veja [[Login-e-conta]]. Na home/ajuda, só comandos e rótulos
antes de `:` levam a cor de destaque; explicações na cor padrão.
`accent_color` inválida não bloqueia: vale a padrão, com aviso e WARN no
`doctor`.

### Outros grupos de chaves

| Chaves | Função |
| :--- | :--- |
| `multiple_disc_prefix`, `multiple_disc_one_dir`, `multiple_disc_track_format`, `continuous_track_numbers` | Organização e numeração multidisco |
| `lyrics`, `lyrics_providers`, `lyrics_translation_lang`, `lyrics_auto_translation`, `lyrics_word_sync`, `lyrics_format`, `lyrics_location`, `embed_lyrics`, `save_lrc` | Consulta, provedor, idioma, tradução automática opt-in e gravação de letras (detalhe em [[Biblioteca-e-templates]]) |
| `save_cover_file`, `embed_art`, `og_cover`, `saved_art_size`, `embedded_art_size` | Gravação, fonte e tamanho de capas |
| `multi_value_tags` (canônico), `artists_with_comma`, `musicbrainz` | Tags multivaloradas, nomes com vírgula protegidos e IDs MusicBrainz |
| `blacklist` | Arquivo de termos que filtram lançamentos |
| `since_date`, `before_date` | Intervalo de lançamento |
| `interactive_layout`, `interactive_sort_date`, `interactive_skip_quality` | Apresentação e seleção interativas |

Nomes legados continuam lidos (ex.: `no_lrc_files` além dos citados
acima). A precedência e as variáveis disponíveis podem variar por opção —
confira o comentário da chave em `docs/config.example.ini` ou a ajuda do
comando. `config set` valida opções e valores conhecidos e conserva os
comentários existentes do arquivo.

### Destino: criação, teste e fallback

`-d`/`--directory` do download prevalece sobre `directory`. O programa cria
o destino escolhido se ele não existir e testa a escrita gravando e
removendo um arquivo de prova; pasta ausente não provoca fallback enquanto
puder ser criada e testada. Se o caminho preferido (local, externo ou
`icloud:`) não puder ser resolvido, criado ou gravado, prepara o diretório
padrão da plataforma e baixa ali só naquela operação, avisando motivo e
caminho efetivo, sem alterar o `config.ini`: fora do iOS é
`Qobuz Downloads` relativo à pasta de trabalho atual; no iOS/a-Shell vale
o resolvedor de `QOBUZ_DL_IOS_HOME` (normalmente
`~/Documents/Qobuz Downloads`). O padrão também é criado e testado; se
também indisponível, o comando termina com erro explícito sobre os dois
destinos. Falha local de I/O depois do início da gravação (ex.: `ENOSPC`)
é erro de armazenamento, não de rede: não aciona fallback de qualidade
nem download segmentado e não troca nem reinicia o destino — libere
espaço/corrija e repita no mesmo local; parcial não conta como concluído.
`--no-*` na linha de comando pode prevalecer sobre a opção do config.

### Perfis

Cada perfil mantém configuração, credenciais, bancos e fila separados (a
pasta de músicas é a do config de cada perfil); perfil novo abre o
assistente na primeira utilização:

```bash
qobuz-dl --perfil trabalho dl "<URL>"
qobuz-dl config perfis
export QOBUZ_DL_PROFILE=trabalho
```

### Variáveis de ambiente

| Variável | Uso |
| :--- | :--- |
| `CONFIG_DIR` | Diretório de configuração |
| `QOBUZ_DL_PROFILE` | Seleciona o perfil |
| `QOBUZ_DL_IOS_HOME` | Raiz opcional para caminhos relativos em fluxos iOS |
| `QOBUZ_DL_ICLOUD` | Substitui o caminho detectado do atalho `icloud:` no a-Shell (pasta existente) |
| `QOBUZ_DL_PROXY` | Proxy; a flag prevalece |
| `QOBUZ_DL_DISABLE_KEYRING` | `1` arquivo de credenciais; `0` keyring |
| `QOBUZ_DL_LIMIT_RATE` | Limite total de velocidade |
| `QOBUZ_DL_FILA_DIR` | Caminho alternativo da fila |
| `QOBUZ_DL_MXM_TRADUCAO`, `QOBUZ_DL_MXM_ISRC` | `off` desativa consultas específicas do Musixmatch |
| `QOBUZ_DL_DISABLE_METADATA_CACHE` | `1` desliga o cache de metadados (leitura, até 12 h) |
| `QOBUZ_DL_DEMORA` | Aviso de demora (publicado no PyPI; 2.8.3 atual): `off` desliga, `quiet` cala até 60 s, `json` só evento estruturado em stderr — [[Home-e-terminal]] |

Há variáveis adicionais para eventos/hooks, caixas de terminal, iCloud e
modo Atalho — veja a seção de ambiente do README e
`docs/EVENTOS_E_HOOKS.md` no repositório.

## iOS/a-Shell

Caminhos ficam dentro de `Documents`: `~/...` e absoluto do container sem
`/Documents` resolvem para `~/Documents` preservando subpastas. Se o
a-Shell trocar de container e o `directory` apontar para o UUID antigo
com sufixo `Documents/...`, o programa regrava uma vez como
`~/Documents/...`, preservando comentários e ordem; destino externo
realmente indisponível (iCloud/Arquivos) é preservado sem regravar, e
`--dry-run`/consultas não gravam nada. `doctor --fix` também aplica.
Destino inacessível na hora de baixar usa o default canônico só naquela
operação, sem alterar o arquivo — veja [[Solução-de-problemas]].

Proteja `credentials.json` em backups, volumes e sincronizações: o
`config.ini` copiado sozinho não transporta o token do keyring, e a saída
de `qobuz-dl config` oculta credenciais — não publique arquivos de
configuração completos.

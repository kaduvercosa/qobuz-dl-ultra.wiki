# Solução de problemas

Comece com `qobuz-dl doctor`. O diagnóstico verifica configuração, bancos, Keyring e pasta. Ele não altera nada sem `--fix`; essa opção aplica apenas correções consideradas seguras, como permissão do `config.ini` e criação da pasta de downloads. `doctor --json` fornece saída para análise automatizada.

## Login e credenciais

| Sintoma | O que verificar |
|---|---|
| `401 Unauthorized` ou token recusado | Rode `qobuz-dl login` para renovar o fluxo OAuth; ou refaça o método manual com `qobuz-dl auth -l`/`qobuz-dl login --manual`. Confirme assinatura e conexão. |
| Keyring indisponível em NAS, servidor ou WSL | Configure `disable_keyring = true`; o token é armazenado em `credentials.json` com permissão `0600`. |
| `config.ini` existe, mas o token não | O arquivo de configuração não transporta o token do Keyring. Autentique a conta novamente no dispositivo de destino. |
| OAuth aguardando retorno | Em máquina sem navegador/callback local, use `qobuz-dl auth --oauth-no-browser`, autorize no navegador e cole a URL completa de retorno. |

Não envie `credentials.json`, token OAuth, URL de callback ou configuração que exponha credenciais. Veja [[Primeiros passos]] e [`docs/AUTH_OAUTH.md`](https://github.com/kaduvercosa/qobuz-dl-ultra/blob/master/docs/AUTH_OAUTH.md).

## Pasta e arquivos

| Sintoma | Resolução |
|---|---|
| Pasta de download sem permissão | Confirme `directory` com `qobuz-dl config get directory`; revise permissões e montagens. Antes de baixar, o programa cria a pasta escolhida se necessário e testa escrita com um arquivo de prova. |
| No a-Shell, `~/...` não grava | Use `~/Documents/...` ou `~/...`; o resolvedor do iOS leva caminhos de home para `Documents`. |
| `icloud:` não encontra destino durante um download | O destino escolhido é tentado primeiro; se não puder ser resolvido, criado ou gravado, o aviso informa a causa e o caminho efetivo do fallback local, apenas nessa operação. No a-Shell, o padrão normalmente é `~/Documents/Qobuz Downloads`, conforme as regras de `QOBUZ_DL_IOS_HOME`. O `config.ini` não muda. `QOBUZ_DL_ICLOUD` precisa apontar para uma pasta iCloud existente. |
| Arquivos não aparecem no iCloud | Confira o caminho efetivo informado no aviso: o download pode ter ido para `Documents` se o destino iCloud estava indisponível. O app não controla a sincronização nem força o download local dos arquivos; isso depende do iOS, da rede e do espaço disponível. |
| Destino escolhido e fallback padrão indisponíveis | O programa cria e testa os dois caminhos. Se nenhum puder ser usado, termina com erro explícito que informa as causas; corrija permissões, montagem ou disponibilidade e tente novamente. |
| `ENOSPC`, quota ou erro de I/O durante a gravação | É falha local de armazenamento, não de rede. A faixa para sem downgrade de qualidade, tentativa segmentada ou troca de pasta. Libere espaço ou corrija o destino e repita o mesmo comando/local; arquivo parcial não conta como concluído. |
| Arquivo `.part` ou pasta incompleta | Repita o mesmo download; a pasta e o relatório permitem retomar faixas pendentes. Para limpar temporários abandonados, confira `qobuz-dl cleanup` antes de usar `--apagar`. |

## Downloads e qualidade

- `--dry-run` mostra o que seria processado sem baixar/gravar.
- Uma faixa indisponível na qualidade pedida pode usar fallback se `allow_quality_fallback` estiver ativado. Use `--no-fallback` para não aceitar nível menor.
- Use `--delay 1` para sequência com pausa; `--limit-rate 2M` para limitar a banda total.
- Se uma faixa falhou ou foi pulada, rode `qobuz-dl retry PASTA` para tentar novamente pelo relatório local.
- `--verify-download` requer FFmpeg. Se o comando não o encontrar, instale a ferramenta do sistema ou não use essa verificação.
- Use `qobuz-dl inspect arquivo.flac` para conferir formato, tags, capa, letras e informações técnicas.

As regras de resolução, criação e fallback estão em [[Configuração]] e [[iOS e a-Shell]]. Uma falha local de I/O após o início não muda o destino; retome no mesmo local depois de corrigir o armazenamento.

## Fila e Atalhos

No a-Shell, use `python3 -m qobuz_dl ...` se o comando não estiver no `PATH`. Um Long Command interrompido à força pode deixar a marca de execução ativa por um intervalo; espere cerca de 30 segundos ou encerre o a-Shell e tente de novo. A fila recusa um segundo consumidor enquanto outra execução a processa. Se um link falhou, consulte `qobuz-dl fila listar` e use `qobuz-dl fila repetir`.

A ação `Execute Long Command` requer a-Shell e suporte ao comando `progress` para o banner. Mantenha o app em primeiro plano. Veja [[iOS e a-Shell]].

## Docker

Para instalar e configurar os volumes desde o início, veja [[Docker]].

| Sintoma | Resolução |
|---|---|
| Sem permissão de gravação em `config` ou `musicas` | Use o Compose do projeto e verifique o UID do container e as permissões das pastas montadas. |
| Assistente exige terminal | Execute uma vez com terminal interativo; comandos sem TTY não podem responder aos prompts iniciais. |
| Arquivos não aparecem em `musicas` | Confira o destino de `directory` e rode `docker compose run --rm qobuz-dl doctor`. |
| `permission denied` com SELinux | Configure rótulo de volume adequado, como `:z`, conforme o Compose do projeto. |
| Docker daemon indisponível | Inicie o serviço Docker e tente de novo. |

## Relatar um problema

Inclua versão (`qobuz-dl --version`), sistema, comando sem segredos e a saída relevante de `qobuz-dl doctor`. Abra uma [issue no repositório](https://github.com/kaduvercosa/qobuz-dl-ultra/issues). Remova tokens, senhas, URLs assinadas e dados pessoais dos registros.

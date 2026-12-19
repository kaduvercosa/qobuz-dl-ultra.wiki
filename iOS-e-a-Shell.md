# iOS e a-Shell

o qobuz-dl-ultra pode ser usado no iPhone/iPad pelo terminal do [a-Shell](https://holzschu.github.io/a-Shell_iOS/). Downloads longos precisam permanecer em primeiro plano: o iOS pode suspender o app quando ele fica em segundo plano.

## Instalar no a-Shell

Instale o pacote no Python do próprio a-Shell e evite extras opcionais que tentem compilar dependências não disponíveis nesse ambiente:

```bash
python3 -m pip install qobuz-dl-ultra
qobuz-dl doctor
```

Se `qobuz-dl` não estiver no `PATH`, use `python3 -m qobuz_dl <comando>`. O pacote deve ser executado dentro do a-Shell, que fornece bibliotecas do sistema próprias. Não use o extra `all` nem instale `requirements-dev.txt` para uso normal. O arquivo `requirements-ashell.txt` é voltado a instalar o checkout em modo editável com dependências de desenvolvimento/testes; veja [[Desenvolvimento]]. `doctor` informa ferramentas e recursos detectados.

## Selecionar a pasta de downloads

A pasta é escolhida pela opção `directory` do `config.ini` (seção `[qobuz]`) ou pela opção `-d`/`--directory` no download. O assistente pergunta a pasta na configuração inicial. Para alterar depois:

```bash
qobuz-dl config set directory "~/Qobuz Downloads"
qobuz-dl dl "<URL>" -d "~/Qobuz Downloads"
```

### Armazenamento local do a-Shell

No sandbox do a-Shell, `~/...` e caminhos absolutos dentro da raiz do container, fora de `Documents`, são resolvidos para dentro de `~/Documents`. Assim, `~/Qobuz Downloads` vira `~/Documents/Qobuz Downloads`. Um caminho que já aponta para `Documents` permanece nesse local. Caminhos relativos são resolvidos no local de documentos aplicável ao a-Shell; para evitar dúvida, prefira explicitar `~/Documents/...` ou `~/...` no `directory`.

### iCloud Drive do a-Shell

Para escolher a pasta iCloud do a-Shell, defina o diretório com o prefixo curto `icloud:` em vez de copiar o caminho interno inteiro:

```bash
qobuz-dl config set directory "icloud:Qobuz Downloads"
qobuz-dl dl "<URL>" -d "icloud:Qobuz Downloads"
```

O prefixo aceita `icloud:Nome`, `icloud:/Nome` e `~iCloud/Nome`, sem distinção entre maiúsculas e minúsculas. O programa procura a pasta do iCloud Drive vinculada ao a-Shell neste dispositivo. Para uma pasta escolhida/externa em Arquivos, passe o caminho absoluto acessível; se a pasta ainda não existir, o caminho deve ter uma pasta-mãe acessível para que o programa a crie. Caminhos absolutos externos válidos não são convertidos para `Documents`.

Se o caminho detectado não servir para uma instalação personalizada, `QOBUZ_DL_ICLOUD` pode apontar para a pasta-base exata, desde que ela exista:

```bash
export QOBUZ_DL_ICLOUD="/caminho/real/da/pasta"
qobuz-dl config set directory "icloud:Qobuz Downloads"
```

**Destino preferido e fallback:** o caminho escolhido por `-d` ou `directory` é sempre tentado primeiro, seja local, externo ou `icloud:`. O programa cria pastas ausentes e testa a escrita com um arquivo de prova antes de baixar. Se o destino não puder ser resolvido, criado ou gravado, usa para aquela operação o default do resolvedor de biblioteca. No a-Shell, o default normalmente é `~/Documents/Qobuz Downloads`, sujeito às regras existentes de `QOBUZ_DL_IOS_HOME`. O aviso informa o motivo e o caminho efetivo; o valor original do `config.ini` permanece intacto e será tentado de novo em outro download. Se o default também não puder ser criado e gravado, o comando termina com erro explícito. Veja [[Configuração]] para as regras gerais.

O atalho `icloud:` aponta para a pasta do iCloud Drive do a-Shell que o app consegue localizar neste aparelho. `QOBUZ_DL_ICLOUD`, quando usado, precisa apontar para uma pasta existente. Caminhos externos escolhidos no app Arquivos também podem ser usados como caminhos absolutos, mas precisam estar acessíveis no sandbox do a-Shell. O programa não controla a sincronização do iCloud nem força o download local de arquivos sob demanda; a disponibilidade e sincronização dependem do iOS, da conta, da rede e do armazenamento. Quando o iCloud não expõe uma pasta gravável, aplica-se o fallback acima.

Uma falha local de escrita depois que o download começa — por exemplo, `ENOSPC` após gravar partes de uma faixa — interrompe a faixa com erro de I/O. Não é tratada como falha de rede: não tenta qualidade inferior ou download segmentado e não muda nem reinicia o destino. Corrija o armazenamento e repita o mesmo comando/local; um arquivo parcial não é tratado como faixa concluída. Configuração, credenciais, bancos e outros registros não são movidos pelo fallback.

O caminho da biblioteca não muda a localização da configuração, dos bancos ou das credenciais. O catálogo e a fila continuam associados ao perfil/configuração local. O app não sincroniza esses dados automaticamente entre dispositivos; usar a biblioteca no iCloud não copia login, banco ou configuração para outro aparelho. A disponibilidade e sincronização dos próprios arquivos dependem do iCloud Drive e do estado de rede/armazenamento do iOS.

## Atalhos do iOS

Para andamento no banner e resumo final, o Atalho deve usar a ação **Execute Long Command** do a-Shell. A a-Shell precisa fornecer o comando `progress` para a apresentação do banner; sem ele, o banner pode desaparecer, mas o comando ainda pode continuar. A conta, configuração, diretório e fila são os mesmos do a-Shell.

```bash
python3 -m qobuz_dl dl --atalho "<URL>"
```

Se o executável estiver no `PATH`, também é possível usar `qobuz-dl dl --atalho ...`. A flag `--atalho-json` acrescenta uma linha JSON ao resumo para automação; não use sem `--atalho`.

Para adicionar um link rapidamente, use a ação **Execute Command** do a-Shell:

```bash
python3 -m qobuz_dl.fila adicionar "<URL>"
```

Depois, inicie o download no a-Shell com `qobuz-dl fila baixar`, ou com um Execute Long Command que invoque `qobuz-dl dl --atalho @fila`. A fila fica separada por perfil. Apenas um consumidor da fila pode baixar por vez. Os links falhos podem voltar à fila com `qobuz-dl fila repetir`. Exemplos e limitações detalhadas em [`docs/IOS_ATALHO.md`](https://github.com/kaduvercosa/qobuz-dl-ultra/blob/master/docs/IOS_ATALHO.md).

## Limites no iOS

- Mantenha o a-Shell em primeiro plano durante downloads longos; iOS pode suspendê-lo em segundo plano.
- Os hooks que executam shell (`--on-complete`, `--on-error`, `--on-finish`) não rodam no a-Shell. `--events`, `--webhook`, `--ntfy` e `--rescan` não dependem da criação desse processo e são as integrações descritas como funcionais no iOS.
- Bibliotecas opcionais com dependências compiladas podem não instalar ou funcionar. Não instale extras às cegas; consulte `doctor`.
- O iCloud depende de o diretório estar acessível e gravável no aparelho. Se não estiver, o aviso identifica o motivo e o download usa o default local apenas naquela operação; confira o caminho efetivo antes de procurar os arquivos. A sincronização para a nuvem continua sob controle do iOS.

## Fluxo completo com o app Atalhos

O fluxo recomendado separa a adição rápida de links do comando de longa duração. Assim o Atalho pode receber links do compartilhamento do iOS e deixar a-Shell baixar a fila em primeiro plano.

1. Instale o a-Shell, instale `qobuz-dl-ultra` dentro dele, rode `qobuz-dl doctor` e faça login. A configuração, token, fila e biblioteca são locais a este a-Shell/perfil.
2. Crie um Atalho de **adicionar link** e habilite-o na folha de compartilhamento. Receba a entrada do Atalho como URL/texto e adicione uma ação a-Shell **Execute Command** em modo **In App**. Use `python3 -m qobuz_dl.fila adicionar "LINK"`, substituindo `LINK` pela entrada recebida. Mostre o resultado da ação com **Show Result** ou **Show Notification**. O retorno indica se o link foi aceito e se já existe um download em andamento.
3. Crie um Atalho separado para baixar. Adicione a ação **Execute Long Command** do a-Shell com:

   ```bash
   qobuz-dl dl --atalho @fila
   ```

   Depois da ação, mostre a saída com **Show Notification** ou **Show Result**. A fila é processada até esvaziar; links com falha ficam registrados e podem voltar à fila.
4. Abra o a-Shell e mantenha-o em primeiro plano durante o download. O banner mostra fase, álbum e faixa, e o resultado final apresenta totais e falhas. O suporte ao comando `progress` é necessário para o banner. Em iPad sem título do banner, consulte `python3 -m qobuz_dl.fila listar` com **Execute Command** para ver o item ativo.

Para baixar sem fila, um Long Command pode executar `qobuz-dl dl --atalho "URL"`; para uma lista finita use um único comando com vários links. O iOS executa um Long Command por vez. O botão de parar atua entre comandos, não no meio de uma lista já iniciada. Separe os links em ações distintas se precisar parar entre lançamentos. `--atalho-json` acrescenta um resumo JSON para lógica do Atalho e só pode ser usado junto com `--atalho`.

Gerencie a fila pelo a-Shell com `qobuz-dl fila`, `fila adicionar`, `fila listar`, `fila repetir`, `fila limpar` e `fila baixar`. `python3 -m qobuz_dl.fila` oferece as mesmas ações e é útil dentro dos Atalhos. Um único consumidor processa a fila por vez; se um download estiver rodando, links adicionados entram para processamento. Se houver falha, `fila repetir` devolve links pendentes de nova tentativa. Para fluxos avançados, fila sob download ativo, watchdog e limitações do banner, veja [`docs/IOS_ATALHO.md`](https://github.com/kaduvercosa/qobuz-dl-ultra/blob/master/docs/IOS_ATALHO.md).

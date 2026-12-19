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

**Se o iCloud estiver indisponível durante um download:** o destino escolhido é tentado primeiro. Pastas ausentes são criadas quando possível; se o caminho realmente não puder ser resolvido, criado ou gravado, aquele download usa o default do resolvedor de biblioteca — normalmente `~/Documents/Qobuz Downloads` no a-Shell. O resolvedor também aplica as regras já existentes para `QOBUZ_DL_IOS_HOME`. O aviso mostra a causa e o caminho efetivo. O valor original (`icloud:...`) permanece no `config.ini` e volta a ser tentado quando o iCloud estiver acessível. Se nem o default puder ser usado, o download falha com erro explícito. Essa regra só afeta a saída da operação de download; configurações, credenciais, bancos e registros independentes não são movidos.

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
- O iCloud depende de o diretório estar acessível no aparelho. Se ficar indisponível, downloads que usam `icloud:` avisam e recorrem ao default local de `Documents`; confira o caminho efetivo exibido antes de buscar os arquivos.

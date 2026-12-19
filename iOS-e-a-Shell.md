# iOS e a-Shell

O qobuz-dl-ultra roda no iPhone e no iPad pelo [a-Shell](https://holzschu.github.io/a-Shell_iOS/), e dá para disparar downloads por um **Atalho** do iOS.

## Instalação no a-Shell

- Use o que já vem instalado e **não** instale os extras de recursos (podem exigir compilação). O `requirements-dev.txt` só é necessário para rodar testes.
- Rode `qobuz-dl doctor` para ver o que está disponível.
- O repositório inclui `requirements-ashell.txt` e `constraints-ashell.txt` para o ambiente do a-Shell.
- Se o comando `qobuz-dl` não existir no PATH, use `python3 -m qobuz_dl ...`.

## Pastas e permissões

- `directory` com `~/...` é entendido como dentro de `~/Documents` (a raiz do container do app não é gravável). Pasta externa do iCloud/Arquivos fica onde está.
- `QOBUZ_DL_IOS_HOME` define a pasta base no a-Shell/iOS.
- Não há Keyring no a-Shell: o token vai para `credentials.json` com permissão `0600`.

## Limitações do iOS

- Os hooks `--on-complete`, `--on-error` e `--on-finish` não rodam (o sistema não cria processos). `--webhook`, `--ntfy`, `--rescan` e `--events` funcionam.
- Deixe a tela ligada em downloads longos: o iOS suspende apps em segundo plano.

## Baixar por um Atalho

Com `--atalho`, o download roda no **Execute Long Command** do a-Shell e avisa cada etapa no banner do iOS, com resumo final em texto puro para a notificação.

```bash
# Execute Long Command
python3 -m qobuz_dl dl --atalho "LINK"

# Atalho rápido (Execute Command): só adiciona o link à fila
python3 -m qobuz_dl.fila adicionar "LINK"
```

Com a fila, o Atalho só adiciona e você baixa quando quiser, direto no a-Shell:

```bash
qobuz-dl fila            # lista o que espera, baixa e falhou
qobuz-dl fila baixar     # o mesmo que: qobuz-dl dl @fila
qobuz-dl fila repetir    # devolve à fila os que falharam
qobuz-dl fila limpar     # apaga links
```

Passo a passo completo, com o Compartilhamento do iOS: [`docs/IOS_ATALHO.md`](https://github.com/kaduvercosa/qobuz-dl-ultra/blob/master/docs/IOS_ATALHO.md).

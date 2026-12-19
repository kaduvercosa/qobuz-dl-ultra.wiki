# Solução de problemas

Comece sempre por `qobuz-dl doctor`: ele diagnostica config, bancos e pasta de downloads, sem alterar nada e sem mostrar segredos.

## Login e token

| Sintoma | Causa e solução |
|---|---|
| `401 Unauthorized` | token inválido ou expirado. Rode `qobuz-dl login` (ou `qobuz-dl -r`) e entre de novo |
| Erro de Keyring em servidor, NAS ou WSL | no assistente, desative o Keyring (`disable_keyring = true`): o token vai para `credentials.json` com permissão `0600` |
| "O config.ini existe, mas sem o token" | arquivo copiado de outra máquina com Keyring. Refaça com `qobuz-dl -r` |

## Docker

| Sintoma | Causa e solução |
|---|---|
| `Sem permissão para gravar em ...` | a pasta do computador não aceita escrita do usuário `qobuz` (UID 1000). Rode `sudo chown -R 1000:1000 config musicas` |
| "O assistente precisa de um terminal" | o comando rodou sem terminal (`-T`, agendador). Rode uma vez normalmente para configurar |
| Arquivos não aparecem em `musicas` | pasta de download fora da pasta montada. Rode `docker compose run --rm qobuz-dl doctor` |
| `permission denied` no Fedora/RHEL | SELinux: acrescente `:z` ao fim das linhas de volume do `docker-compose.yml` |
| `Cannot connect to the Docker daemon` | o Docker não está rodando |

Dentro do container a pasta de músicas é sempre `/home/qobuz/QobuzDownloads`. Use esse caminho nos comandos.

## Downloads

- **Álbum ficou `[INCOMPLETE]`:** rode o mesmo comando de novo; só o que falhou é baixado.
- **Muitas faixas e medo de bloqueio:** use `--delay 1` (sequencial, com intervalo entre faixas).
- **Faixa indisponível:** o programa deixa um marcador `<nº>. <título> [INDISPONÍVEL].missing.txt` na pasta, que some quando ela baixa na tentativa seguinte.
- **Conferir o que há num arquivo:** `qobuz-dl inspect arquivo.flac` mostra tags, capas embutidas, letras e diagnóstico.
- **Terminal estreito ou celular:** use `--ui compact` ou `--layout cartao`.

## a-Shell

- `login: command not found`: use `python3 -m qobuz_dl ...`.
- Falha em `dlopen` ou dependência compilada: não instale os extras no a-Shell. Veja [[iOS e a-Shell]].
- Um Long Command travado deve ser finalizado, senão a fila fica "em andamento" e o próximo `dl @fila` recusa.

## Ainda com problema?

Abra uma [issue](https://github.com/kaduvercosa/qobuz-dl-ultra/issues) com a versão (`pip show qobuz-dl-ultra`), o sistema e a saída do `qobuz-dl doctor`. **Nunca** cole o `config.ini` nem o `credentials.json`: eles guardam o seu token.

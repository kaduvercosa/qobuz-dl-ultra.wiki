# Automação

## `--progress-json` — para interfaces gráficas

```bash
qobuz-dl --quiet dl <url> --progress-json
```

Emite **uma linha JSON por evento** no stdout (`track-start`, `track-done`), pensado para ser consumido por uma GUI web ou app que envolva o downloader.

Combine com `--quiet` para ter um stream limpo, sem texto humano misturado.

### Limitação importante

**Não existe evento `track_failed`.** Uma interface que consuma esse stream não é notificada de falhas — precisa inferir por timeout ou pelo código de saída do processo. Se você está construindo um frontend, planeje isso.

### Consumindo em Python

```python
import json
import subprocess

proc = subprocess.Popen(
    ["qobuz-dl", "--quiet", "dl", url, "--progress-json"],
    stdout=subprocess.PIPE, text=True,
)
for line in proc.stdout:
    try:
        evento = json.loads(line)
    except json.JSONDecodeError:
        continue          # linha que não é JSON
    print(evento.get("event"), evento.get("track_title"))

codigo = proc.wait()
if codigo != 0:
    print("houve falhas — o stream JSON não as reporta")
```

---

## Cron

```cron
# radar diário às 8h
0 8 * * * qobuz-dl --quiet radar

# sincronizar uma playlist toda madrugada
30 3 * * * qobuz-dl --quiet sp https://play.qobuz.com/playlist/12345 --yes

# reconciliar o banco no domingo
0 4 * * 0 qobuz-dl --quiet --sync-db "/media/hd/musica"
```

O `--quiet` evita e-mails do cron a cada execução. As cores já são desligadas automaticamente quando a saída não é um terminal, então `--no-color` é redundante aqui — mas não faz mal.

### Cuidado com `sp --yes`

O `sync-playlist` **apaga arquivos locais** que saíram da playlist remota. Só coloque `--yes` no cron depois de rodar manualmente algumas vezes e confiar no comportamento. Veja [[Comandos]].

### Ambiente do cron

O cron roda com um ambiente mínimo. Se você usa perfis via `CONFIG_DIR`, declare explicitamente:

```cron
CONFIG_DIR=/home/usuario/perfis/hires
0 8 * * * qobuz-dl --quiet radar
```

E use caminhos absolutos para o executável se ele não estiver no `PATH` padrão:

```cron
0 8 * * * /home/usuario/.local/bin/qobuz-dl --quiet radar
```

---

## systemd — vigiar uma pasta continuamente

O `--watch` fica em execução indefinidamente, o que combina com um serviço.

`~/.config/systemd/user/qobuz-watch.service`:

```ini
[Unit]
Description=qobuz-dl-ultra - retro-marcacao automatica de letras
After=network-online.target

[Service]
Type=simple
Environment=CONFIG_DIR=%h/.config
ExecStart=%h/.local/bin/qobuz-dl --quiet --watch "%h/Musica"
Restart=on-failure
RestartSec=30

[Install]
WantedBy=default.target
```

```bash
systemctl --user daemon-reload
systemctl --user enable --now qobuz-watch
systemctl --user status qobuz-watch
journalctl --user -u qobuz-watch -f
```

---

## Lotes com shell

### Trilhas sonoras a partir de uma lista

```bash
while read -r nome; do
  qobuz-dl --quiet lucky "$nome OST" -n 2 -q 27
done < lista-de-animes.txt
```

### Retentar com registro de falhas

```bash
#!/usr/bin/env bash
set -uo pipefail

FALHAS="falhas.txt"
: > "$FALHAS"

while read -r url; do
  [ -z "$url" ] && continue
  if ! qobuz-dl --quiet dl "$url"; then
    echo "$url" >> "$FALHAS"
  fi
  sleep 5
done < urls.txt

if [ -s "$FALHAS" ]; then
  echo "Falhas registradas em $FALHAS:"
  cat "$FALHAS"
fi
```

O `sleep` entre itens reduz o risco de bloqueio pela API — o mesmo raciocínio do `--delay`.

### Conferir antes de baixar em massa

```bash
while read -r url; do
  qobuz-dl --quiet dl "$url" --dry-run
done < urls.txt | tee previsao.txt
```

---

## Perfis independentes

```bash
# arquivo Hi-Res
CONFIG_DIR=~/perfis/hires qobuz-dl -r

# biblioteca MP3 para o celular
CONFIG_DIR=~/perfis/mobile qobuz-dl -r

# usando
CONFIG_DIR=~/perfis/hires qobuz-dl dl <url>
```

Cada perfil tem `config.ini` **e banco de dados próprios** — então o histórico de downloads é independente. Isso é o que permite baixar o mesmo álbum em qualidades diferentes para destinos diferentes sem o banco de um interferir no outro.

Facilite com aliases no `.bashrc`:

```bash
alias qdl-hires='CONFIG_DIR=~/perfis/hires qobuz-dl'
alias qdl-mobile='CONFIG_DIR=~/perfis/mobile qobuz-dl'
```

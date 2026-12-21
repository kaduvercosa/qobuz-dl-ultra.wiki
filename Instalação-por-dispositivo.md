# Instalação por dispositivo

O qobuz-dl-ultra é um pacote Python publicado no PyPI. Você precisa de Python 3.10 ou mais novo (veja [[Python-3.10-a-3.15]]) e de uma conta Qobuz ativa. A instalação básica é a mesma em todo lugar:

```bash
pip install qobuz-dl-ultra
qobuz-dl login
qobuz-dl dl "https://play.qobuz.com/album/..."
```

Abaixo estão as particularidades de cada sistema. Para escolher entre PyPI e master, veja [[Estado-master-e-PyPI]]. Para o guia detalhado, veja também [[Instalação]].

## Windows

1. Instale o Python de https://www.python.org/downloads/ marcando **Add python.exe to PATH**.
2. Abra o PowerShell ou o Prompt de Comando:

```powershell
py -m pip install --upgrade qobuz-dl-ultra
qobuz-dl login
```

3. Se `qobuz-dl` não for reconhecido, feche e reabra o terminal ou use `py -m qobuz_dl_ultra`.

Dica: evite pastas sincronizadas em tempo real (OneDrive) para downloads grandes; prefira um disco local e ajuste `download_dir` em [[Configuração]].

## macOS

```bash
brew install python   # ou use o Python do python.org
python3 -m pip install --user qobuz-dl-ultra
qobuz-dl login
```

Se o comando não estiver no PATH, adicione `~/Library/Python/3.x/bin` ao PATH ou instale com `pipx`:

```bash
brew install pipx && pipx ensurepath
pipx install qobuz-dl-ultra
```

## Linux (Debian/Ubuntu e derivados)

```bash
sudo apt update && sudo apt install -y python3 python3-pip pipx
pipx ensurepath
pipx install qobuz-dl-ultra
qobuz-dl login
```

Em distribuições com Python gerenciado externamente (PEP 668), prefira `pipx` ou um ambiente virtual em vez de `pip install` no sistema:

```bash
python3 -m venv ~/.venvs/qobuz && ~/.venvs/qobuz/bin/pip install qobuz-dl-ultra
```

## Android (Termux)

```bash
pkg update && pkg install python
pip install qobuz-dl-ultra
termux-setup-storage
qobuz-dl login
```

- Use poucos workers (`--workers 2`) e baixe para o armazenamento interno; cartões SD lentos viram gargalo (veja [[Desempenho-e-paralelismo]]).
- Mantenha o Termux em primeiro plano ou use `termux-wake-lock` em downloads longos.

## iPhone/iPad (a-Shell)

No iOS, o caminho suportado é o app **a-Shell** (terminal com Python):

```bash
pip install qobuz-dl-ultra
qobuz-dl login
```

Limitações do iOS: downloads param quando o app vai para segundo plano e o acesso a pastas é restrito ao contêiner do a-Shell/Arquivos. Para bibliotecas grandes, prefira baixar no computador e sincronizar os arquivos.

## Raspberry Pi e servidores/NAS

```bash
python3 -m pip install --user qobuz-dl-ultra
qobuz-dl login
```

- Em Pi 3 ou anterior, use `--workers 2` e qualidade 6 (FLAC 16/44.1) para não saturar CPU e rede.
- Em servidor/NAS, a fila persistente e o agendamento (cron/systemd) funcionam bem; veja [[Comandos]] e [[Desempenho-e-paralelismo]].
- Guarde a configuração fora de pastas públicas: ela contém o token (veja [[Login-e-conta]]).

## Verificar a instalação

```bash
qobuz-dl version
qobuz-dl doctor
```

O `doctor` confere Python, dependências, configuração e acesso à rede, e sugere correções. Se algo falhar, veja [[Solução-de-problemas]].

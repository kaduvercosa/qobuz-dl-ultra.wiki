# Instalação

Requisitos: **Python 3.10 ou superior** e uma **assinatura ativa** do Qobuz. `ffmpeg`/`ffprobe` e `fpcalc` são opcionais e não vêm pelo pip (são programas do sistema).

## Opção A: PyPI (recomendado)

```bash
pip install qobuz-dl-ultra
```

Depois use `qobuz-dl` (ou `qdl`) em qualquer pasta. Também funciona `python -m qobuz_dl`.

## Opção B: código-fonte

```bash
git clone https://github.com/kaduvercosa/qobuz-dl-ultra.git
cd qobuz-dl-ultra
pip3 install -r requirements.txt
```

## Extras opcionais

O pacote traz só o núcleo. O resto você escolhe por extra, por exemplo `pip install "qobuz-dl-ultra[watch,covers]"`.

| Extra | Instala | Para quê |
|---|---|---|
| `speed` | rapidfuzz, brotli | fuzzy mais rápido e respostas HTTP comprimidas |
| `covers` | Pillow | recompactar capas acima do limite de 16 MB do FLAC |
| `watch` | watchdog | `qobuz-dl watch`: injeta letras em arquivos novos |
| `duplicates` | pyacoustid | fingerprint de áudio no `--find-duplicates` (precisa do `fpcalc`) |
| `genius` | lyricsgenius | letras via Genius |
| `analyze` | numpy | análise espectral no `inspect` |
| `enhanced` | aiolimiter | protege a API contra rajadas |
| `all` | todos | todos os recursos opcionais |

No **a-Shell** não instale os extras: use o que já vem instalado. Veja [[iOS e a-Shell]].

## Opção C: Docker (NAS e servidores)

A imagem já traz Python, FFmpeg e os extras. Use sempre o `docker-compose.yml` do projeto: ele cuida de permissões, Keyring e pasta de download.

```bash
git clone https://github.com/kaduvercosa/qobuz-dl-ultra.git
cd qobuz-dl-ultra
docker compose run --rm qobuz-dl dl "https://play.qobuz.com/album/..."
```

Na primeira execução abre o assistente de configuração. Os arquivos aparecem em `./musicas` e a configuração em `./config`. Para atualizar: `docker compose pull`.

O passo a passo completo (permissões, SELinux, pastas de NAS, backup) está no [README](https://github.com/kaduvercosa/qobuz-dl-ultra#opção-c--uso-com-docker).

## Atualizar

```bash
qobuz-dl update          # confere o PyPI e pergunta antes de atualizar
qobuz-dl update --check  # só confere (código de saída 10 se há versão nova)
```

Em Docker, código-fonte e a-Shell o `update` só mostra o que fazer.

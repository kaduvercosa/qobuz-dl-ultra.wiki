# Instalação

O projeto requer Python 3.10 ou superior e uma assinatura ativa do Qobuz para funções autenticadas. `ffmpeg`/`ffprobe` e `fpcalc` são programas externos opcionais; não vêm instalados pelo pacote Python.

## PyPI

```bash
python -m pip install qobuz-dl-ultra
qobuz-dl --version
```

O comando também pode ser chamado como `qdl`. Outra forma de iniciar é `python -m qobuz_dl`.

## Código-fonte

```bash
git clone https://github.com/kaduvercosa/qobuz-dl-ultra.git
cd qobuz-dl-ultra
python -m pip install -r requirements.txt
```

Para desenvolver e testar, use `requirements-dev.txt`; veja [[Desenvolvimento]].

## Extras opcionais

O pacote básico instala o núcleo. Instale extras somente quando precisar do recurso indicado:

| Extra | Dependência | Recurso |
|---|---|---|
| `speed` | `rapidfuzz`, `brotli` | comparações fuzzy mais rápidas e respostas HTTP comprimidas |
| `covers` | Pillow | recompactar capas que excedem o limite de 16 MB de um bloco FLAC |
| `watch` | `watchdog` | comando `watch`, que injeta letras em arquivos novos |
| `duplicates` | `pyacoustid` e o executável de sistema `fpcalc` | busca de duplicatas por impressão digital de áudio |
| `genius` | `lyricsgenius` | dependência opcional; não faz parte da cascata padrão de letras sincronizadas |
| `analyze` | `numpy` | análise espectral do comando `inspect` |
| `enhanced` | `aiolimiter` | limitação adicional de rajadas à API |
| `all` | todos os extras acima | instala todos os recursos opcionais |

Exemplo: `python -m pip install "qobuz-dl-ultra[covers,watch]"`. O FFmpeg é necessário para verificar/decodear áudio e calcular ReplayGain localmente. `fpcalc` é necessário além do extra `duplicates`.

## Docker

A imagem inclui Python, FFmpeg e os extras. Use os arquivos Compose do projeto para manter configuração e downloads em pastas montadas:

```bash
git clone https://github.com/kaduvercosa/qobuz-dl-ultra.git
cd qobuz-dl-ultra
docker compose run --rm qobuz-dl dl "https://play.qobuz.com/album/..."
```

Na primeira execução, o assistente pede as opções de configuração. O Compose monta `./config` e `./musicas`; dentro do container, a biblioteca fica em `/home/qobuz/QobuzDownloads`. Em NAS, confira permissões da pasta e, se aplicável, as opções do SELinux. O guia do [README sobre Docker](https://github.com/kaduvercosa/qobuz-dl-ultra#opção-c-uso-com-docker) cobre montagem, permissões e backup.

## Atualizar

```bash
qobuz-dl update          # verifica PyPI e pede confirmação quando aplicável
qobuz-dl update --check  # apenas verifica; retorna 10 se houver versão nova
```

No Docker, a-Shell e instalação a partir do código-fonte, `update` informa como atualizar em vez de substituir o ambiente. Em Docker, use `docker compose pull`.

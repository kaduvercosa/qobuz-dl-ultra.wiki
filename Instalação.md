# Instalação

Requer **Python 3.10 ou superior**.

> Histórico da declaração: versões antigas diziam `requires-python = “>=3.6”`, o pip instalava em 3.6/3.7/3.8 e você recebia `SyntaxError` na primeira execução. Isso foi corrigido para `>=3.9`, e depois elevado para `>=3.10`. O motivo do último ajuste: o `mutagen` 1.48.0 removeu suporte a Python 3.9, então quem instalava em 3.9 recebia **silenciosamente** o `mutagen` 1.47.0 — uma combinação que nunca foi testada. Declarar `>=3.10` troca uma falha silenciosa por uma mensagem clara do pip.

## Via pip

```bash
pip install qobuz-dl-ultra
```

Instala dois comandos equivalentes: **`qobuz-dl`** e o atalho **`qdl`**.

Isso traz o **núcleo**: 17 dependências, todas Python puro exceto o `cryptography` — que é indispensável, porque a autenticação da API do Qobuz usa HKDF + AES. Download, busca, metadados, letras via Qobuz, `radar` e `stats` funcionam só com o núcleo.

## Extras

Recursos que dependem de pacotes compilados ou pesados ficam em extras opcionais. Em desktop, o caminho mais simples é pegar tudo:

```bash
pip install “qobuz-dl-ultra[all]”
```

| Extra | Instala | Habilita |
|---|---|---|
| `speed` | `rapidfuzz`, `brotli` | comparação de nomes mais rápida; descompressão Brotli |
| `covers` | `Pillow` | recompactar capa acima do limite de 16 MB do FLAC |
| `watch` | `watchdog` | `--watch` |
| `duplicates` | `pyacoustid` | `--find-duplicates` por impressão digital acústica |
| `genius` | `lyricsgenius` | letras no Genius quando o Qobuz não tem |
| `all` | todos acima | - |
| `dev` | `pytest`, `pytest-asyncio`, `pytest-httpx`, `ruff` | rodar a suíte de testes |


Ou combine só o que quiser: `pip install “qobuz-dl-ultra[speed,covers]”`.

Sem um extra, o recurso avisa o que instalar em vez de dar `ImportError`:

```
[!] —watch precisa do extra ‘watch’.
    Instale com: pip install ‘qobuz-dl-ultra[watch]’
```

A única exceção é a comparação de nomes, que **não** desaparece: sem `rapidfuzz` ela usa o `difflib` da biblioteca padrão. Mais lento, mesmo resultado. Para ver qual motor está ativo:

```bash
python -c “from qobuz_dl.fuzzy import nome_do_motor; print(nome_do_motor())”
```

> Nota sobre o `lyricsgenius`: ele era **usado** pelo código mas nunca foi **declarado** como dependência, dentro de um `try/except ImportError`. Numa instalação limpa a busca no Genius simplesmente nunca funcionava, sem avisar. Agora está no extra `genius`.

## Do repositório

```bash
git clone https://github.com/kaduvercosa/qobuz-dl-ultra
cd qobuz-dl-ultra
pip install -e .
```

O `-e` (editável) faz suas alterações no código valerem imediatamente, sem reinstalar.

## Binários externos

Duas funcionalidades precisam de programas fora do pip:

```bash
# Debian / Ubuntu
sudo apt install ffmpeg libchromaprint-tools

# macOS
brew install ffmpeg chromaprint

# Arch
sudo pacman -S ffmpeg chromaprint

# Windows
winget install ffmpeg
```

| Binário | Usado por | Sem ele |
|---|---|---|
| `ffmpeg` | `--verify-download`, remux | a verificação de integridade é pulada com aviso; o download continua |
| `fpcalc` | `--find-duplicates` | cai para comparação por metadados |


Os dois são **verificados uma vez na inicialização**. Antes não eram, e a consequência era ruim de diagnosticar: a falta do `ffmpeg` só aparecia como `FileNotFoundError` dentro da verificação de integridade, que roda **por arquivo** — um álbum de 14 faixas gerava 14 mensagens de falha que pareciam 14 arquivos corrompidos, quando o problema era um só e era de instalação.

O `fpcalc` só é cobrado quando você usa `—find-duplicates`. Não faz sentido exigir Chromaprint de quem só quer baixar um álbum.

A busca inclui `$APPDIR/bin`, onde o a-Shell traz ffmpeg nativo.

## Docker

Há um `Dockerfile` no repositório. Ao rodar em contêiner, **desative o keyring** — sem um agente de credenciais, ele falha silenciosamente e você vê erro de autenticação com um token válido. Responda “yes” quando o assistente perguntar, ou defina `disable_keyring = true` no `config.ini`.

Monte um volume para persistir configuração e banco:

```bash
docker run -v ~/qobuz-config:/config -e CONFIG_DIR=/config ...
```

## iOS e iPadOS

O projeto suporta [a-Shell](https://holzschu.github.io/a-Shell_iOS/) explicitamente.

```bash
pip install qobuz-dl-ultra
```

A detecção é automática: quando `”Containers/Data/Application”` aparece no `$HOME`, a configuração é redirecionada para `~/Documents` — a única pasta persistente e visível no app Arquivos. Você pode forçar o caminho com `QOBUZ_DL_IOS_HOME`.

**Instale sem extras.** O a-Shell só instala pacotes Python puro — a documentação dele diz que o compilador C ainda não produz bibliotecas dinâmicas. O núcleo foi montado exatamente por isso: nenhum pacote compilado além do `cryptography`, que o a-Shell já embute pronto.

> **Não rode `pip install —upgrade cryptography` no a-Shell.** O a-Shell embute o `cryptography` como framework pré-compilado; o wheel do PyPI falha no `dlopen` e quebra o ambiente ([issue #797](https://github.com/holzschu/a-shell/issues/797)). Por isso o `pyproject.toml` declara `cryptography` **sem piso de versão**, de propósito — com piso, o pip forçaria esse upgrade. Há um comentário no arquivo e um teste (`test_cryptography_sem_piso_de_versao`) para que ninguém “melhore” isso sem ler o motivo.

Limitações nesse ambiente:

- Os extras `speed`, `covers`, `watch` e `duplicates` não instalam. O programa detecta a ausência e segue funcionando.
- Sem `rapidfuzz`, a comparação de nomes usa `difflib`. Mais lento, mesmo resultado.
- Sem `fpcalc`: `—find-duplicates` usa automaticamente o modo por metadados (artista + título + duração).
- O `ffmpeg` nativo do a-Shell normalmente é encontrado em `$APPDIR/bin` — nada a instalar.
- Use `—max-workers 1` — memória é escassa.

## Verificando

```bash
qobuz-dl            # deve mostrar a tela inicial
qobuz-dl -h         # ajuda completa
```

Próximo passo: [[Configuração]].

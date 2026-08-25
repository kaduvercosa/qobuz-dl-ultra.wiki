# Saída no Terminal

Esta área foi reescrita na versão 2.4.8.2.

## O que era antes

A saída vinha de **três canais sem nenhuma coordenação**:

| Canal | Onde aparecia |
|---|---|
| `print()` cru | `cli.py` (85×), `retro_tagger` (24×), `radar` (17×), `qopy` (10×) |
| `logging` | `core` (54×), `sync_playlist` (34×), `sync` (19×), `downloader` (14×) |
| `tqdm.write` | `lyrics_engine`, `downloader` |

Além disso: a largura do terminal era calculada em **sete lugares diferentes**, com limites e fallbacks distintos; os pontos de quebra de layout eram 52, 60, 70, 90 ou 115 conforme o arquivo; não existia `--quiet`, `--verbose` nem `--no-color`; e sequências ANSI truecolor eram emitidas sem verificar se havia um terminal do outro lado.

## O que é agora

Uma **camada única de apresentação** (`qobuz_dl/ui.py`) por onde toda a saída passa, com um único lock e um único ponto de escrita. Mensagens de log de todos os módulos são roteadas para o mesmo canal das barras de progresso, de modo que texto e barras não competem pela mesma linha.

---

## As três flags

```bash
qobuz-dl --quiet dl <url>        # só avisos e erros — ideal para cron
qobuz-dl --verbose dl <url>      # diagnóstico nível DEBUG
qobuz-dl --no-color dl <url>     # sem cores ANSI
```

| Flag | Curta | Efeito |
|---|---|---|
| `--verbose` | `-v` | mensagens de diagnóstico (DEBUG) |
| `--quiet` | — | apenas avisos e erros |
| `--no-color` | — | desliga cores (respeita também `NO_COLOR`) |

### Funcionam em qualquer posição

```bash
qobuz-dl stats --quiet      # ✓
qobuz-dl --quiet stats      # ✓ — equivalente
```

> Na versão anterior, a primeira forma falhava com `unrecognized arguments: --quiet` — justamente a ordem que a maioria das pessoas digita.

---

## Adaptação automática

### Largura

A interface se ajusta ao terminal, entre **32 e 100 colunas**, com dois pontos de quebra de layout (60 e 90). Testada de 32 a 120 colunas sem estouro de linha.

Force uma largura específica com `COLUMNS`:

```bash
COLUMNS=60 qobuz-dl stats
```

### Cor

A detecção respeita, **nesta ordem de precedência**:

1. `NO_COLOR` — se definida, sem cor, ponto final
2. `FORCE_COLOR` — força cor mesmo sem terminal
3. `TERM=dumb` — sem cor
4. se a saída é um terminal de verdade

Em pipe ou redirecionamento para arquivo, a saída sai limpa automaticamente. Para forçar cores num pager:

```bash
FORCE_COLOR=1 qobuz-dl stats | less -R
```

> Antes da 2.4.8.2 isso não funcionava. O `colorama.init(autoreset=True)` substituía o `sys.stdout` por um wrapper que **removia** as sequências ANSI quando a saída não era um TTY — então `FORCE_COLOR` nunca tinha efeito.

### Glifos

Em terminais sem UTF-8, os caracteres degradam automaticamente:

| Original | Fallback |
|---|---|
| `━` | `=` |
| `█` | `#` |
| `─` | `-` |

E se ainda assim houver erro de codificação, existe um fallback adicional. Antes, um terminal legado do Windows (cp437/cp1252) podia **derrubar o download inteiro** por causa de um único caractere.

---

## Vocabulário visual

```
[+] operação concluída
[*] etapa em andamento
[!] aviso
[-] item pulado
```

A cor de destaque é a que você escolheu no `qobuz-dl -r` (chave `accent_color` no `config.ini`).

---

## Variáveis de ambiente relevantes

| Variável | Efeito |
|---|---|
| `NO_COLOR` | desliga cores — [padrão no-color.org](https://no-color.org/) |
| `FORCE_COLOR` | força cores mesmo sem terminal |
| `COLUMNS` | força a largura da interface |
| `TERM=dumb` | desliga cores |

---

## Saída legível por máquina

Para GUIs e integrações, veja [[Automação]]:

```bash
qobuz-dl --quiet dl <url> --progress-json
```

Emite uma linha JSON por evento no stdout. O `--quiet` mantém o stream limpo.

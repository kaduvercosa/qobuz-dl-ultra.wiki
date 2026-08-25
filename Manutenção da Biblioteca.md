# Manutenção da Biblioteca

Ferramentas para quem tem uma coleção grande. São **flags do comando principal**, não subcomandos.

## `--sync-db` — reconstruir o banco a partir do disco

```bash
qobuz-dl --sync-db
qobuz-dl --sync-db "/media/hd/musica"
```

Escaneia os arquivos locais, lê os **IDs do Qobuz gravados nas tags** e restaura as entradas ausentes no banco.

É a ferramenta que salva a sua vida quando você:

- perde ou corrompe o `qobuz_dl.db`;
- troca de máquina levando só a música;
- migra a biblioteca para outro disco;
- consolida coleções baixadas em momentos diferentes.

Sem isso, o programa acharia que nada foi baixado e reprocessaria a coleção inteira.

> Depende de as tags de identificação estarem presentes. Se você baixou com `--no-album-url-tag`, os arquivos não têm de onde recuperar o ID.

---

## `--find-duplicates` — duplicatas por som, não por nome

```bash
qobuz-dl --find-duplicates "/media/hd/musica"
```

Sistema **híbrido**, escolhido automaticamente conforme o ambiente:

| Ambiente | Método |
|---|---|
| Desktop (com `fpcalc`) | impressão digital acústica via [Chromaprint/AcoustID](https://acoustid.org/chromaprint) |
| Celular / iPad | metadados: artista + título + duração |

O modo acústico é o interessante: ele identifica **a mesma gravação** mesmo que nomes de arquivo e tags sejam completamente diferentes — inclusive entre um FLAC e um MP3, ou entre a versão de álbum e a de coletânea.

O modo por metadados é bem mais fraco (erra em faixas homônimas, não pega grafias diferentes), mas é o que dá para fazer sem o binário.

Escaneia arquivos `.flac` e `.mp3`.

### Instalando o fpcalc

```bash
sudo apt install libchromaprint-tools    # Debian/Ubuntu
brew install chromaprint                 # macOS
sudo pacman -S chromaprint               # Arch
```

Se o comando reclamar ou cair para metadados no desktop, é isso que está faltando.

---

## `--watch` — vigiar uma pasta

```bash
qobuz-dl --watch "/media/hd/musica"
```

Monitora a pasta com `watchdog` e roda a retro-marcação de letras automaticamente quando novos arquivos de áudio aparecem. Fica em execução até ser interrompido.

Veja [[Automação]] para rodar como serviço systemd.

---

## `stats` — o que você tem

```bash
qobuz-dl stats
qobuz-dl stats --artistas
```

Leitura **puramente local** — não precisa de rede nem de login.

Mostra:

- total de downloads, álbuns, faixas avulsas;
- artistas e álbuns únicos;
- distribuição por qualidade e por formato, com medidores visuais;
- ranking dos artistas mais baixados (`--artistas` lista todos).

---

## `--purge` — apagar o banco

```bash
qobuz-dl -p
```

Zera o histórico. Os arquivos de áudio **não** são tocados, mas o programa passa a não saber mais o que você já tem.

> Na maioria dos casos em que se pensa em `--purge`, o que se quer de fato é `--sync-db` (reconciliar com a realidade do disco) ou `--no-db` (ignorar o banco só nesta execução).

---

## Sobre o banco de dados

SQLite em `qobuz_dl.db`, tabela `downloads`.

| Coluna | Conteúdo |
|---|---|
| `id` | ID do Qobuz |
| `media_type` | `album` ou `track` |
| `quality` | qualidade pedida |
| `file_format` | FLAC, MP3 |
| `quality_met` | se a qualidade pedida foi de fato obtida |
| `bit_depth`, `sampling_rate` | características reais do arquivo |
| `saved_path` | onde foi salvo |
| `status` | estado do download |
| `url` | URL de origem |
| `release_date`, `artist`, `album` | metadados para as estatísticas |

### A chave primária é `(id, quality)`

Isso é intencional e importante: o mesmo álbum pode estar registrado em **qualidades diferentes**, e um upgrade de `6` para `27` não sobrescreve o registro anterior. Você mantém o histórico de que já tinha aquele álbum em lossless antes de pegar o Hi-Res.

A coluna `quality_met` distingue "pedi 27 e recebi 27" de "pedi 27 e o fallback me deu 6" — o que permite, mais adiante, achar o que vale a pena tentar baixar de novo.

### Migração automática

O `create_db()` faz **migração de esquema automática**, inclusive de bancos antigos que não tinham as colunas de qualidade, artista e álbum. Bancos da v1 são migrados preservando o histórico de IDs.

---

## Rotina mensal sugerida

```bash
qobuz-dl --sync-db "/media/hd/musica"
qobuz-dl --find-duplicates "/media/hd/musica"
qobuz-dl lyrics "/media/hd/musica"
qobuz-dl stats
```

Reconcilia o banco, acha redundâncias, preenche letras faltantes e mostra onde a coleção está.

# Inspect, COMMENT e links

O comando `inspect` mostra tudo o que o qobuz-dl-ultra sabe sobre um link ou arquivo local antes de baixar: metadados, qualidade disponível e qualidade real. Junto com a tag `COMMENT` gravada nos arquivos e com os links especiais `qobuz://`/`udl://`, ele é a principal ferramenta de diagnóstico e automação.

## Inspect de um link

```bash
qobuz-dl inspect "https://play.qobuz.com/album/..."
qobuz-dl inspect "https://play.qobuz.com/track/..." --deep
```

A saída mostra artista, álbum, faixas, duração, ISRC, gravadora, data e as qualidades oferecidas. Com `--deep`, ele consulta a qualidade real de cada faixa (veja [[Qualidade-real]]) sem baixar o áudio completo.

Use `--json` para saída estruturada, ideal para scripts:

```bash
qobuz-dl inspect <link> --json > album.json
```

## Inspect de arquivo local

```bash
qobuz-dl inspect ~/Musica/Artista/Album/01\ -\ Faixa.flac
```

Para arquivos locais, o inspect lê as tags e o cabeçalho do áudio e mostra formato, sample rate, bit depth, duração, capa embutida e a tag `COMMENT`. É a forma rápida de conferir se um download antigo está íntegro e na qualidade esperada. Para varrer a biblioteca inteira, veja [[Biblioteca-e-templates]].

## A tag COMMENT

Ao baixar, o qobuz-dl-ultra grava na tag `COMMENT` um resumo legível, por exemplo:

```text
Qobuz FLAC 24-bit/96kHz | ISRC USRC12345678 | qobuz-dl-ultra 1.4.2
```

Ela registra a fonte, a qualidade real entregue e o ISRC, sem expor sua conta ou token. Players e organizadores que leem `COMMENT` mostram essa informação; o comando `retag` (veja [[Biblioteca-e-templates]]) pode regravá-la em arquivos antigos.

## Links especiais

```bash
qobuz-dl links "https://play.qobuz.com/album/..."
```

O comando `links` gera formas equivalentes do mesmo conteúdo:

| Formato | Exemplo | Uso |
|---|---|---|
| Web | `https://play.qobuz.com/album/...` | Abrir no navegador/app |
| `qobuz://` | `qobuz://album/...` | Abrir no app do Qobuz, quando suportado |
| `qobuz-dl://` | `qobuz-dl://album/...` | Atalhos e automações que chamam o qobuz-dl-ultra |
| `udl://` | `udl://qobuz/album/...` | Orquestrador udl (veja [[Orquestrador-udl]]) |
| Comando | `qobuz-dl dl <link>` | Colar direto no terminal |

Todos esses formatos também são aceitos como entrada do `dl`, do `inspect` e da fila (veja [[Comandos]]), então você pode guardar links `udl://` em notas, playlists de texto ou scripts e baixar depois.

## Diagnóstico rápido

1. Link não baixa: rode `inspect` para ver se o conteúdo existe na sua região e plano (veja [[Login-e-conta]]).
2. Qualidade menor que a esperada: `inspect --deep` e [[Qualidade-real]].
3. Arquivo suspeito: `inspect` local e, para muitos arquivos, `library verify` em [[Biblioteca-e-templates]].

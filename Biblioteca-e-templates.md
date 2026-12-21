# Biblioteca e templates

Depois de baixar, o `qobuz-dl-ultra` pode organizar a coleção para você: renomear no padrão, mover para a estrutura de pastas certa, completar capas e letras, e — se você quiser — corrigir tags em massa. Esta página explica as operações de biblioteca e o sistema de templates que nomeia arquivos e pastas.

> ⚠️ Operações em massa alteram muitos arquivos. Comece sempre com `--dry-run` (simulação) e, quando disponível, com o backup de tags. Veja [Solução de problemas](Solucao-de-problemas) se algo sair do padrão.

## Templates: como os nomes são montados

Um template é uma string com variáveis entre chaves. Variáveis comuns:

| Variável | Significado |
| --- | --- |
| `{artist}` | Artista da faixa |
| `{albumartist}` | Artista do álbum |
| `{album}` | Nome do álbum |
| `{title}` | Título da faixa |
| `{tracknumber}` | Número da faixa |
| `{discnumber}` | Número do disco |
| `{year}` | Ano de lançamento |
| `{genre}` | Gênero |
| `{quality}` | Qualidade (ex.: `FLAC`, `MP3 320`) |
| `{label}` | Gravadora |
| `{isrc}` | Código ISRC |
| `{composer}` | Compositor |

Exemplo de template de pasta + arquivo:

```text
{albumartist}/{year} - {album}/{tracknumber} - {title}
```

Isso produz algo como:

```text
Daft Punk/2013 - Random Access Memories/01 - Give Life Back to Music.flac
```

### Regras de segurança dos templates

- Caracteres inválidos para o sistema de arquivos (`/`, `:`, `*`, `?` etc.) são substituídos automaticamente.
- Nomes muito longos são truncados de forma segura, preservando a extensão.
- Em álbuns com vários discos, `{discnumber}` evita colisão de faixas com o mesmo número.
- Variáveis vazias não quebram o caminho: o template é limpo de separadores duplicados.

## Organizar a biblioteca existente

```bash
qobuz-dl-ultra organize ~/Musica --dry-run
```

O `organize` lê as tags dos arquivos já baixados e propõe mover/renomear cada um conforme o template configurado. Com `--dry-run`, nada é alterado: você vê a lista de movimentos antes.

Sem `--dry-run`, os arquivos são movidos. Pastas que ficarem vazias podem ser removidas com a opção correspondente (veja `qobuz-dl-ultra organize --help`).

## Completar capas e letras que faltam

```bash
qobuz-dl-ultra repair ~/Musica --dry-run
```

O reparo de biblioteca procura álbuns sem capa (`cover.jpg`) ou faixas sem letra e tenta completar a partir do catálogo, sem baixar o áudio de novo. Veja também [Inspect, COMMENT e links](Inspect-COMMENT-e-links) para diagnosticar o que falta em cada arquivo.

## Corrigir tags em massa

```bash
qobuz-dl-ultra retag ~/Musica --dry-run
```

O `retag` regrava as tags a partir dos metadados oficiais do álbum, corrigindo grafias, anos e gêneros inconsistentes. Antes de gravar, um backup das tags originais é criado quando a opção está ativa, para você poder desfazer.

## Detectar duplicados

```bash
qobuz-dl-ultra dedupe ~/Musica --dry-run
```

O `dedupe` encontra faixas repetidas (mesmo ISRC ou mesmo título/artista/duração) e mostra quais cópias seriam removidas, mantendo a de maior qualidade. Nada é apagado sem a sua confirmação fora do `--dry-run`.

## Boas práticas

1. Rode `--dry-run` primeiro e leia o plano inteiro.
2. Faça backup da pasta antes da primeira reorganização grande.
3. Defina o template uma vez na configuração (veja [Configuração](Configuracao)) para downloads novos e biblioteca antiga ficarem consistentes.
4. Depois de organizar, rode um `inspect` de amostra para conferir tags e capas.

# qobuz-dl-ultra

Baixe e organize música **Lossless e Hi-Res do Qobuz** direto do terminal: no PC, num servidor/NAS (Docker) e até no iPhone/iPad, pelo a-Shell.

> Requer uma **assinatura ativa** do Qobuz. Projeto independente, sem afiliação ao Qobuz.

## Comece em 1 minuto

```bash
pip install qobuz-dl-ultra
qobuz-dl login
qobuz-dl dl "<URL de álbum, faixa, artista ou playlist>"
```

## O que ele faz

- **Qualidade real:** FLAC Lossless/Hi-Res, mostrando sempre a qualidade de fato de cada faixa, nunca o teto configurado.
- **Tags completas:** créditos, campos multivalorados (`--multi-tags`), ReplayGain, IDs do MusicBrainz (opcional) e preservação do que já existe no arquivo.
- **Letras sincronizadas:** `.lrc` e embutidas, com cascata de provedores, tradução e pausas `♪ ♪ ♪`.
- **Capa Apple HQ** com prova de identidade por UPC/ISRC.
- **Download resiliente:** retomada inteligente, arquivo `.part`, pastas `[IN PROGRESS]`/`[INCOMPLETE]`.
- **Biblioteca:** catálogo local (`library.db`), `scan`, sync de favoritos, revisão e duplicatas.
- **Modo interativo**, fila de links, Atalhos do iOS, hooks (webhook, ntfy, Plex/Jellyfin/Navidrome).

## Páginas da Wiki

| Página | Para quê |
|---|---|
| [[Instalação]] | PyPI, código-fonte, Docker e extras |
| [[Primeiros passos]] | Login, assistente de configuração e primeiros downloads |
| [[Comandos]] | Visão geral dos comandos e das flags mais usadas |
| [[Configuração]] | `config.ini`, perfis, proxy, variáveis de ambiente e nomes de pasta |
| [[Letras]] | Provedores, tradução, pausas e letras retroativas |
| [[Tags e capas]] | Metadados, multi-tags, capa Apple HQ, ReplayGain e MusicBrainz |
| [[Biblioteca]] | Catálogo local, scan, favoritos e retomada |
| [[iOS e a-Shell]] | iPhone/iPad, Atalhos e fila de links |
| [[Solução de problemas]] | Erros comuns e como resolver |
| [[Desenvolvimento]] | Rodar os testes e contribuir |

## Projetos irmãos

- [tidal-dl-ultra](https://github.com/kaduvercosa/tidal-dl-ultra): o mesmo conceito para o Tidal.
- [ultra-core](https://github.com/kaduvercosa/ultra-core): o núcleo compartilhado (letras, tags, biblioteca, terminal) usado pelos dois.

Uma biblioteca que mistura Qobuz e Tidal funciona nos dois programas.

Documentação completa dos comandos: [`docs/COMANDOS.md`](https://github.com/kaduvercosa/qobuz-dl-ultra/blob/master/docs/COMANDOS.md). Versão em inglês do README: [`README.en.md`](https://github.com/kaduvercosa/qobuz-dl-ultra/blob/master/README.en.md).

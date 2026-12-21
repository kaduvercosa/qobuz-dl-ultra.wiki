# Configuração

O `qobuz-dl-ultra` guarda a configuração em um arquivo local por perfil, criado no primeiro `login` ou pelo comando `config`. Esta página resume onde o arquivo fica, quais chaves existem e como ajustar sem quebrar nada.

## Onde fica a configuração

- **Linux/macOS**: `~/.config/qobuz-dl-ultra/config.json` (ou `$XDG_CONFIG_HOME/qobuz-dl-ultra/`).
- **Windows**: `%APPDATA%\qobuz-dl-ultra\config.json`.
- **Termux/Android**: `~/.config/qobuz-dl-ultra/config.json` dentro do ambiente Termux.

Perfis adicionais (`--perfil nome`) ficam em subpastas próprias, cada um com login e preferências separados. Veja [Login e conta](Login-e-conta).

> 🔒 O arquivo pode conter tokens de sessão. Não compartilhe, não coloque em repositório público e não cole em issues. Veja [Login e conta](Login-e-conta).

## Ver e editar pelo terminal

```bash
qobuz-dl config show          # mostra a configuração atual (segredos mascarados)
qobuz-dl config set quality 27
qobuz-dl config set download_dir ~/Musica
qobuz-dl config edit          # abre no editor padrão ($EDITOR)
```

Alterar pelo comando `config` valida a chave e o valor antes de gravar; editar o JSON na mão também funciona, mas um erro de sintaxe faz o programa voltar aos padrões e avisar.

## Chaves principais

| Chave | Padrão | Significado |
| --- | --- | --- |
| `quality` | `27` | Qualidade padrão: `5` MP3 320, `6` FLAC 16/44.1, `7` Hi-Res até 24/96, `27` Hi-Res até 24/192. Veja [Qualidade real](Qualidade-real) |
| `download_dir` | `~/Music` | Pasta raiz dos downloads |
| `workers` | `4` | Downloads simultâneos. Veja [Desempenho e paralelismo](Desempenho-e-paralelismo) |
| `folder_template` | `{albumartist}/{year} - {album}` | Template de pastas |
| `track_template` | `{tracknumber} - {title}` | Template de nome de arquivo |
| `embed_cover` | `true` | Embutir capa nas tags |
| `save_cover_file` | `true` | Salvar `cover.jpg` na pasta do álbum |
| `lyrics` | `true` | Baixar letras quando disponíveis |
| `skip_existing` | `true` | Pular faixas já baixadas e íntegras |
| `resume` | `true` | Retomar downloads interrompidos |
| `proxy` | *(vazio)* | Proxy HTTP/HTTPS/SOCKS opcional |
| `language` | `pt-BR` | Idioma da interface |

Templates aceitam as variáveis descritas em [Biblioteca e templates](Biblioteca-e-templates).

## Variáveis de ambiente

Variáveis de ambiente têm prioridade sobre o arquivo e são úteis em scripts e contêineres:

```bash
QOBUZ_DL_QUALITY=6 qobuz-dl dl <link>
QOBUZ_DL_DOWNLOAD_DIR=/mnt/musica qobuz-dl dl <link>
QOBUZ_DL_WORKERS=2 qobuz-dl dl <link>
```

Opções na linha de comando têm prioridade sobre variáveis de ambiente, que têm prioridade sobre o arquivo de configuração.

## Restaurar os padrões

```bash
qobuz-dl config reset
```

Isso apaga as preferências do perfil atual, mas **não** apaga downloads nem a biblioteca. Para sair da conta e remover o token, use o comando de logout descrito em [Login e conta](Login-e-conta).

## Backup e migração

Para levar a configuração para outra máquina, copie a pasta do perfil ou use os comandos de exportação/importação descritos em [Comandos](Comandos). Trate o backup como segredo: ele pode conter o token de sessão.

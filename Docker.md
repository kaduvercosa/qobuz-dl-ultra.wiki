# Docker

A imagem publicada inclui Python, FFmpeg e extras opcionais. O Compose fornecido prepara volumes, permissões e configuração inicial. Use `docker compose run --rm qobuz-dl ...` na pasta que contém o `docker-compose.yml`; os arquivos não precisam ser copiados para dentro do container.

## Requisitos

- Docker Engine no Linux com plugin Docker Compose, Docker Desktop no Windows/macOS ou o runtime de containers do NAS.
- Acesso de rede para baixar a imagem e autenticar no Qobuz.
- Assinatura ativa do Qobuz.
- Permissão de leitura e escrita para as pastas persistentes no host.

Confirme a instalação:

```bash
docker --version
docker compose version
```

## Instalação e primeira execução

1. Obtenha o Compose e o inicializador do projeto:

   ```bash
   git clone https://github.com/kaduvercosa/qobuz-dl-ultra.git
   cd qobuz-dl-ultra
   ```

   Para o fluxo pronto são necessários `docker-compose.yml` e `docker/iniciar.py`. Execute os comandos seguintes nessa pasta.

2. Inicie um comando com terminal interativo:

   ```bash
   docker compose run --rm qobuz-dl dl "https://play.qobuz.com/album/..."
   ```

   Na primeira execução, Docker baixa a imagem e o assistente configura a conta, a qualidade, os nomes e as preferências. Faça login pelo OAuth ou forneça o token do Web Player. É possível pular o login e autenticar depois.

3. Na pergunta sobre a pasta de downloads, aceite o valor sugerido com Enter. O inicializador direciona o destino para `/home/qobuz/QobuzDownloads`, que está ligado à pasta `musicas` no host. A configuração e os bancos ficam em `config`.

O Compose cria essas pastas ao lado do arquivo. A estrutura resultante é:

```text
qobuz-dl-ultra/
├── config/   # config.ini, credentials.json e bancos persistentes
├── musicas/  # arquivos de áudio e auxiliares
├── docker-compose.yml
└── docker/iniciar.py
```

O serviço auxiliar `permissoes` ajusta o dono dos diretórios. Antes de cada comando, `docker/iniciar.py` testa escrita nos volumes, abre o assistente se a configuração não existir e corrige destino de download fora do volume. Se alterar a configuração, o inicializador guarda uma cópia `config.ini.bak` antes de regravá-la. A ferramenta roda como usuário sem privilégios no container; o serviço auxiliar usa root apenas para ajustar permissões.

## Uso diário

```bash
# Baixar álbum, faixa, artista ou playlist

docker compose run --rm qobuz-dl dl "URL_DO_QOBUZ"

# Corrigir tags na biblioteca montada

docker compose run --rm qobuz-dl tags /home/qobuz/QobuzDownloads

# Verificar configuração, volumes e ambiente

docker compose run --rm qobuz-dl doctor

# Refazer o assistente de configuração

docker compose run --rm qobuz-dl -r
```

Use caminhos **do container** nos comandos: a biblioteca padrão dentro dele é `/home/qobuz/QobuzDownloads`. Sem um TTY, o assistente não pode responder às perguntas; execute a primeira configuração sem `-T` e sem agendador não interativo.

## Volumes e pastas do NAS

O Compose monta `./config` em `/home/qobuz/.config/qobuz-dl` e `./musicas` em `/home/qobuz/QobuzDownloads`. A configuração deve ser uma pasta, não apenas o arquivo `config.ini`, porque o programa grava arquivos atomicamente e mantém bancos e credenciais ao lado do INI.

Para usar um caminho externo, altere a parte anterior aos dois-pontos da montagem em **ambos** os serviços (`permissoes` e `qobuz-dl`):

```yaml
volumes:
  - ./config:/home/qobuz/.config/qobuz-dl
  - /volume1/musica:/home/qobuz/QobuzDownloads
```

Não altere a parte do caminho interno. O Compose usa o usuário `qobuz`, normalmente UID 1000. Se a montagem não permitir gravação, confira `docker compose run --rm --entrypoint id qobuz-dl` e conceda escrita ao UID/GID indicado. Em mounts SMB/NFS ou Docker Desktop, `chown` pode não funcionar; ajuste as permissões no compartilhamento. Em Fedora, RHEL ou CentOS com SELinux, pode ser necessário acrescentar `:z` ao volume, por exemplo `./musicas:/home/qobuz/QobuzDownloads:z`.

Por padrão o Compose ajusta o diretório da biblioteca, sem percorrer todo o conteúdo. Se uma biblioteca antiga pertence a outro usuário e `tags` precisa alterar esses arquivos, o serviço de permissões pode usar `chown -R qobuz:qobuz /home/qobuz/QobuzDownloads`; isso pode levar tempo numa biblioteca grande.

## Token e segurança

O container não tem Keyring do sistema. A configuração ativa o armazenamento de credenciais em `credentials.json` no volume `config`, com permissão `0600`; o arquivo não é o `config.ini` e não é criptografado. Apenas o dono do arquivo deve ter acesso. O Compose monta `config` no host, então esse token persiste entre containers e também está incluído em qualquer cópia de segurança dessa pasta.

Não compartilhe `config`, não o envie a issues nem o inclua em Git. Adicione `config/` e `musicas/` ao `.gitignore` se mantiver checkout local. Proteja backups, permissões do NAS e acesso a variáveis de ambiente com tokens. Para renovar uma credencial recusada ou incompleta, refaça o assistente:

```bash
docker compose run --rm qobuz-dl -r
```

## Atualizar e fazer backup

```bash
docker compose pull
cp -a config config-backup
```

Faça backup da configuração e da biblioteca conforme sua rotina; a pasta `config` contém segredo de autenticação e bancos locais. `qobuz-dl update` não substitui a imagem Docker.

## Problemas comuns

| Sintoma | Verificação |
|---|---|
| `Sem permissão para gravar` | Confirme que as pastas do host são graváveis pelo usuário da imagem; veja UID/GID e suporte do NAS a `chown`. |
| Assistente exige terminal | Rode sem `-T`, com TTY, para concluir a configuração inicial. |
| `401 Unauthorized` | Token recusado ou expirado; execute `docker compose run --rm qobuz-dl -r`. |
| Arquivos não aparecem em `musicas` | Rode `doctor` e confirme `directory` como `/home/qobuz/QobuzDownloads`. |
| `permission denied` em SELinux | Acrescente o rótulo `:z` à montagem conforme necessário. |
| Docker não conecta ao daemon | Inicie Docker Desktop ou o serviço Docker do sistema. |

Veja também [[Instalação]], [[Configuração]] e [[Solução de problemas]].

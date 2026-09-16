# Wiki: Servidor Pessoal de Música (Qobuz + Navidrome)

Este documento reúne todo o processo de montagem de um servidor pessoal de streaming de música em uma instância Ubuntu (EC2), usando **qobuz-dl-ultra** para baixar músicas em Lossless/Hi-Res do Qobuz e **Navidrome** como servidor de streaming compatível com Subsonic/OpenSubsonic.

---

## Visão Geral da Arquitetura

```text
Qobuz (assinatura) 
   │
   ▼
qobuz-dl-ultra (pipx, usuário ubuntu)
   │
   ▼
/srv/media/Music (biblioteca FLAC/Hi-Res)
   │
   ▼
Navidrome (systemd, usuário navidrome)
   │
   ▼
Clientes móveis (Symfonium, Ultrasonic, Amperfy, play:Sub, Substreamer)
```

- **Download**: `qobuz-dl-ultra`, instalado via `pipx` no usuário `ubuntu`.
- **Biblioteca**: pasta `/srv/media/Music`, compartilhada entre o downloader e o Navidrome.
- **Servidor de streaming**: Navidrome, rodando como serviço systemd sob o usuário `navidrome`.
- **Extensões**: sistema de plugins `.ndp` do Navidrome (ex.: Apple Music Metadata Agent).
- **Clientes**: apps Android/iOS compatíveis com Subsonic/OpenSubsonic.

---

## 1. Instalando o qobuz-dl-ultra

### Por que não usar `pip install` direto

No Ubuntu moderno (24.04+), o Python do sistema é "externally managed" (PEP 668). Tentar instalar pacotes diretamente com `pip` falha com:

```text
error: externally-managed-environment
```

A solução recomendada é usar **pipx**, que cria um ambiente virtual isolado para aplicativos de linha de comando, sem misturar dependências com o Python do sistema.

### Passo a passo

```bash
# Instalar pipx e dependências
sudo apt update
sudo apt install -y pipx python3-venv

# Garantir que o PATH inclua os binários do pipx
pipx ensurepath
export PATH="$HOME/.local/bin:$PATH"

# Instalar o qobuz-dl-ultra
pipx install qobuz-dl-ultra

# Confirmar instalação
pipx list
command -v qdl
```

O executável instalado se chama `qdl` (ou `qobuz-dl`, dependendo da versão), localizado em:

```text
/home/ubuntu/.local/bin/qdl
```

O ambiente virtual isolado fica em:

```text
/home/ubuntu/.local/share/pipx/venvs/qobuz-dl-ultra
```

### Verificando a versão instalada

Nem toda versão aceita `--version`. Use:

```bash
pipx list
pipx runpip qobuz-dl-ultra show qobuz-dl-ultra
```

### Atualizando o pacote

```bash
# Backup da configuração antes de atualizar
cp -a ~/.config/qobuz-dl ~/.config/qobuz-dl.backup-$(date +%Y%m%d-%H%M%S)

# Atualizar
pipx upgrade qobuz-dl-ultra

# Se não resolver, reinstalar
pipx reinstall qobuz-dl-ultra
```

**Nunca use `sudo` com o `qdl`** — isso faria o programa procurar configuração em `/root` em vez de `/home/ubuntu`.

---

## 2. Configuração e Autenticação no Qobuz

### Localização dos arquivos de configuração

```text
~/.config/qobuz-dl/config.ini      → configurações e credenciais
~/.config/qobuz-dl/qobuz_dl.db     → banco de IDs já baixados
```

### Resetando a configuração

```bash
qdl -r
```

Isso recria o `config.ini` e pede as credenciais novamente (e-mail, senha, diretório de destino, etc.).

### Problema comum: erro 401 Unauthorized

Sintoma:

```text
httpx.HTTPStatusError: Client error '401 Unauthorized' for url 
'https://www.qobuz.com/api.json/0.2/user/login'
```

**Causa raiz**: o login por e-mail/senha pode ser bloqueado pelo Qobuz (mudanças de segurança na API), enquanto o campo `user_auth_token` fica vazio no `config.ini`.

**Solução**: obter um `user_auth_token` válido de uma sessão de navegador ativa:

1. Fazer login em [play.qobuz.com](https://play.qobuz.com).
2. Abrir DevTools (`F12`) → aba **Network**.
3. Localizar uma requisição para `www.qobuz.com/api.json`.
4. Nos **Request Headers**, copiar o valor de `X-User-Auth-Token`.
5. Usar o comando de autenticação do programa:
   ```bash
   qdl auth
   ```
6. Colar o token quando solicitado.

**Nota sobre entrada invisível**: ao colar senhas ou tokens em prompts protegidos (estilo `getpass`), nada aparece na tela — nem caracteres, nem asteriscos. Isso é esperado; basta colar e pressionar Enter.

Teste rápido para confirmar que a colagem funciona no terminal:

```bash
read -rsp 'Cole um teste e pressione Enter: ' TESTE; echo
echo "Caracteres recebidos: ${#TESTE}"
unset TESTE
```

### Verificando a configuração sem expor segredos

```bash
grep -nE '^(email|password|auth_token|user_auth_token|app_id|secrets|directory)[[:space:]]*=' \
  ~/.config/qobuz-dl/config.ini \
  | sed -E 's/^(email|password|auth_token|user_auth_token|app_id|secrets)[[:space:]]*=.*/\1 = [REMOVIDO]/'
```

### Comandos úteis do qobuz-dl-ultra

```bash
qdl --help              # ajuda geral
qdl dl --help            # ajuda do modo de download direto
qdl -sc                  # mostra configuração atual
qdl auth                 # atualiza credenciais de login
qdl user                 # mostra informações da conta/assinatura
```

### Estrutura de pastas de download

Definida no `config.ini`:

```ini
directory = /srv/media/Music
folder_format = {release_type}/{album_artist} - {album_title} ({year}) [{format} {bit_depth}]
track_format = {track_number} - {track_title}
```

Exemplo de resultado:

```text
/srv/media/Music/album/Artista - Álbum (2024) [FLAC 24-bit]/01 - Faixa.flac
```

### Verificando onde os downloads foram salvos

```bash
find /srv/media/Music -type f -printf '%TY-%Tm-%Td %TH:%TM %p\n' | sort -r | head -50
```

---

## 3. Preparando a Pasta de Biblioteca

### Permissões e propriedade

```bash
sudo chown -R ubuntu:plex /srv/media/Music
sudo find /srv/media/Music -type d -exec chmod 2775 {} \;
sudo find /srv/media/Music -type f -exec chmod 664 {} \;
```

### Garantindo acesso do Navidrome via ACL

```bash
sudo setfacl -R -m u:navidrome:rX /srv/media/Music
sudo find /srv/media/Music -type d \
  -exec setfacl -m u:navidrome:rX,d:u:navidrome:rX {} \;
sudo find /srv/media/Music -type f \
  -exec setfacl -m u:navidrome:r {} \;
```

### Atualizando o Navidrome após novos downloads

```bash
sudo /usr/local/sbin/prepare-music-library
sudo /usr/local/sbin/navidrome-scan
```

---

## 4. Servidor Navidrome

### Arquivo de serviço systemd (referência)

```ini
# /etc/systemd/system/navidrome.service
[Unit]
Description=Your Personal Streaming Service
ConditionFileIsExecutable=/usr/bin/navidrome
After=remote-fs.target network.target

[Service]
ExecStart=/usr/bin/navidrome "service" "execute" "-c" "/etc/navidrome/navidrome.toml"
WorkingDirectory=/var/lib/navidrome
User=navidrome
Restart=on-failure
...
ReadWritePaths=/var/lib/navidrome
ProtectSystem=full

[Install]
WantedBy=multi-user.target
```

Pontos-chave:

- **Arquivo de configuração**: `/etc/navidrome/navidrome.toml`
- **DataFolder**: `/var/lib/navidrome`
- **Usuário do serviço**: `navidrome`
- O sandboxing do systemd (`ProtectSystem=full`, `ReadWritePaths`) restringe gravações a `/var/lib/navidrome`.

### Comandos básicos de administração

```bash
sudo systemctl status navidrome --no-pager
sudo systemctl restart navidrome
sudo journalctl -u navidrome -n 100 --no-pager
sudo journalctl -u navidrome -f          # acompanhar em tempo real
```

### Confirmando a configuração ativa

```bash
sudo grep -nEi '^(DataFolder|Agents|Plugins|Plugin)' \
  /etc/navidrome/navidrome.toml
```

---

## 5. Sistema de Plugins do Navidrome

O Navidrome suporta plugins em formato `.ndp`, executados em sandbox WebAssembly, que estendem funcionalidades (agentes de metadados, scrobblers, letras, etc.).

### Requisito

Requer Navidrome **0.61.0 ou posterior** (verificar com `navidrome --version`).

### Passo a passo geral

```bash
# 1. Criar a pasta de plugins dentro do DataFolder
sudo install -d -o navidrome -g navidrome -m 0755 \
  /var/lib/navidrome/plugins

# 2. Baixar o plugin desejado (exemplo: Apple Music Metadata Agent)
cd /tmp
wget -O apple-music.ndp \
  'https://github.com/navidrome/apple-music-plugin/releases/download/v0.2.0/apple-music.ndp'

# 3. Instalar o arquivo na pasta de plugins
sudo install -o navidrome -g navidrome -m 0644 \
  /tmp/apple-music.ndp \
  /var/lib/navidrome/plugins/apple-music.ndp

# 4. Registrar o agente na configuração (se aplicável)
sudo nano /etc/navidrome/navidrome.toml
# Adicionar ou editar:
# Agents = "apple-music"

# 5. Reiniciar o serviço
sudo systemctl restart navidrome
```

### Ativando pela interface web

1. **Settings → Plugins**
2. Clique em **Rescan**
3. Localize o plugin
4. Ative-o
5. Configure permissões/opções específicas, se solicitado

### Diagnóstico

```bash
sudo journalctl -u navidrome --since "5 minutes ago" --no-pager \
  | grep -iE 'plugin|ndp|wasm|error|failed'
```

---

## 6. Clientes Recomendados

### Android

| Cliente | Download offline | Destaque |
|---|---|---|
| **Symfonium** | Sim | Experiência mais completa, escolha de pasta de armazenamento, ideal para uso avançado (pago) |
| **Ultrasonic** | Sim | Gratuito e open source, boa alternativa simples |
| Substreamer | Sim | Funcional, mas mais básico |

### iOS

| Cliente | Download offline | Destaque |
|---|---|---|
| **Amperfy** | Sim | Interface moderna, downloads organizados |
| **play:Sub** | Sim | Cliente maduro e estável, focado em Subsonic/Navidrome |
| Substreamer | Sim | Mais simples, bom para uso básico |

### Configuração geral de qualquer cliente

1. Adicionar servidor tipo **Subsonic/Navidrome**.
2. Informar a URL do servidor (local ou pelo domínio público/VPN).
3. Usar as mesmas credenciais de acesso ao Navidrome.
4. Testar a conexão.
5. Navegar até um álbum/playlist e usar a opção de **download** para salvar localmente.
6. Garantir que a opção de qualidade esteja em **original/sem transcodificação** para preservar FLAC.

---

## 7. Checklist de Manutenção Recorrente

- [ ] Verificar espaço em disco em `/srv/media/Music`
- [ ] Rodar `qdl` para novos downloads
- [ ] Confirmar permissões/ACL após cada novo download
- [ ] Rodar `navidrome-scan` após adicionar músicas
- [ ] Verificar logs do Navidrome (`journalctl -u navidrome`)
- [ ] Atualizar `qobuz-dl-ultra` periodicamente (`pipx upgrade`)
- [ ] Verificar se o `user_auth_token` do Qobuz ainda é válido
- [ ] Fazer backup de `~/.config/qobuz-dl` e `/var/lib/navidrome`

---

## 8. Referência Rápida de Comandos

```bash
# qobuz-dl-ultra
pipx install qobuz-dl-ultra
pipx upgrade qobuz-dl-ultra
qdl -r                       # resetar configuração
qdl auth                     # atualizar login/token
qdl dl "URL" -d /srv/media/Music
qdl -sc                      # mostrar configuração

# Permissões da biblioteca
sudo chown -R ubuntu:plex /srv/media/Music
sudo setfacl -R -m u:navidrome:rX /srv/media/Music

# Navidrome
sudo systemctl restart navidrome
sudo journalctl -u navidrome -f
sudo /usr/local/sbin/navidrome-scan

# Plugins
sudo install -d -o navidrome -g navidrome -m 0755 /var/lib/navidrome/plugins
sudo install -o navidrome -g navidrome -m 0644 <arquivo>.ndp /var/lib/navidrome/plugins/
```

---

## Notas de Segurança

- Nunca compartilhe o conteúdo integral de `config.ini`, `qobuz_dl.db` ou tokens de autenticação.
- Se um token ou senha for exposto acidentalmente (por exemplo, em logs ou capturas de tela), considere-o comprometido e gere um novo imediatamente.
- Use `sed`/`grep` para sanitizar arquivos de configuração antes de compartilhá-los para diagnóstico.
- Mantenha o Navidrome atualizado para reduzir riscos de segurança, especialmente ao usar o sistema de plugins.

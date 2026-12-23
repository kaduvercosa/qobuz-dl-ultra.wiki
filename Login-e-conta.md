# Login e conta

Requer assinatura ativa do Qobuz. O login é feito pelo comando `auth`
(atalhos: `login`, `user`, `account`, `profile`, `me`, `info`):

| Comando | O que faz |
| :--- | :--- |
| `qobuz-dl login` | Entra pelo OAuth (página oficial do Qobuz no navegador) |
| `qobuz-dl auth --oauth` | O mesmo OAuth, explícito |
| `qobuz-dl auth --oauth-no-browser` | OAuth sem retorno local: mostra o link e aceita a URL de retorno colada (iPad/EC2/servidor sem navegador) |
| `qobuz-dl login --manual` ou `qobuz-dl auth -l` | E-mail + token do Web Player (fluxo manual) |
| `qobuz-dl user` | Mostra conta e assinatura (`auth --json` traz o JSON bruto) |
| `qobuz-dl logout` | Apaga o login salvo neste aparelho (keyring, `credentials.json` e segredo antigo do `config.ini`), sem apagar e-mail nem preferências |
| `qobuz-dl tidal-login` / `tidal-logout` | Sessão Tidal só leitura (OAuth PKCE, sem escrita) para os recursos cruzados |

O assistente de primeira configuração já traz o login embutido (etapa 2,
com opção de pular e entrar depois); para refazer a configuração:
`qobuz-dl -r`. Sem login, comandos que exigem conta mostram uma linha
limpa ("Você não está logado.") e sugerem `qobuz-dl login`, sem traceback.

## OAuth pelo navegador

`qobuz-dl auth --oauth` abre a página oficial do Qobuz e aguarda o retorno
local em `localhost:11111`. No iPad/a-Shell esse retorno também funciona,
sem colar nada. Se o ambiente não abre navegador nem aceita o callback,
o programa pede a URL de retorno para colagem manual — é o mesmo fluxo de
`--oauth-no-browser`:

1. Abra o endereço mostrado pelo programa num navegador.
2. Entre na conta Qobuz e autorize.
3. Copie a URL completa da barra de endereço após o redirecionamento e
   cole no terminal. O programa extrai o código sozinho.

Se o navegador já estiver logado no Qobuz, a página pode só mostrar
"Conexão à Qobuz realizada com sucesso" sem gerar a URL com o código:
abra o endereço numa **aba anônima/privada**, sem sessão. Depois do login
o navegador tenta abrir `localhost:11111/callback?...` e mostra erro de
conexão — isso é o esperado; copie essa URL da barra (pode estar sem o
`http://`) e cole logo: o código é de uso único, expira rápido e **nunca
deve ser compartilhado** (nem em chat, issue ou print).

## Token manual do Web Player

Alternativa ao OAuth, continua disponível: `qobuz-dl login --manual`
pede e-mail e o token do navegador (no Web Player logado: F12 →
Application/Storage → Local Storage de `https://play.qobuz.com` → chave
`localuser` → campo `token`). Cole o token só no prompt do programa —
nunca em chat, issue ou arquivo compartilhado. OAuth e manual usam pares
de credenciais de aplicação diferentes; ao trocar de modo o programa
atualiza o par sozinho, não copie `APP_ID`/segredo de um modo para outro.

## Onde o login fica guardado

O token **nunca** fica em texto puro no `config.ini`: vai para o keyring
do sistema (extra opcional `keyring` desde a 2.7.12:
`pip install "qobuz-dl-ultra[keyring]"`) ou, sem keyring (a-Shell/iOS é
o padrão, Termux, headless/Docker com `disable_keyring = true`, ou extra
não instalado), para `credentials.json` com permissão `0600`, com aviso,
ao lado do `config.ini`. Segredo antigo em texto puro no `config.ini`
migra sozinho na primeira execução (com backup redigido
`config.ini.bak-migracao`) e sai do arquivo. Nunca compartilhe o
`credentials.json` nem a pasta de configuração.

O token só é salvo depois da validação; falha antes disso preserva as
credenciais anteriores. Não há refresh token reutilizável nesse fluxo:
se o token for rejeitado ao iniciar um comando que exige login, o
programa refaz o OAuth uma vez e tenta de novo (falha de rede ou
assinatura inativa não disparam essa recuperação).

## Perfis (mais de uma conta)

`--perfil NOME` (ou `QOBUZ_DL_PROFILE`) usa `config.ini`, token e bancos
separados em `perfis/NOME`; sem a opção, vale o perfil padrão.
`qobuz-dl config perfis` lista os perfis. Veja [[Configuração]].

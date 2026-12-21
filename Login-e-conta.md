# Login e conta

O qobuz-dl-ultra usa a sua conta Qobuz para baixar. O login é feito uma vez por perfil e a sessão fica guardada localmente; você não precisa digitar a senha a cada download.

```bash
qobuz-dl login
```

O comando pede e-mail e senha (a senha não aparece enquanto você digita), valida com o serviço e salva a sessão no arquivo de configuração do perfil (veja [[Configuracao]]). Opções úteis:

```bash
qobuz-dl login --email voce@exemplo.com
qobuz-dl login --relogin        # refaz o login e renova a sessão
qobuz-dl login --quality 27     # já define a qualidade padrão
```

## Token em vez de senha

Quem prefere não digitar a senha no terminal pode usar um token de sessão da própria conta:

```bash
qobuz-dl login --token <token>
```

Trate o token como senha: quem tiver o token acessa a conta. Nunca cole token em issue, chat, captura de tela ou repositório. Se suspeitar de vazamento, troque a senha da conta e faça `--relogin`.

## Ver a conta

```bash
qobuz-dl account     # ou: qobuz-dl whoami
```

Mostra plano, país, limites e data de expiração da assinatura. A qualidade máxima que você pode baixar depende do plano e do álbum; veja [[Qualidade-real]].

## Perfis

Cada perfil tem login e configuração próprios:

```bash
qobuz-dl --perfil trabalho login
qobuz-dl --perfil trabalho dl <link>
qobuz-dl profile list
```

Útil para separar contas, pastas de download ou qualidades. Veja [[Configuracao]].

## Sair e remover a sessão

```bash
qobuz-dl logout
```

Remove o token salvo do perfil atual. Os arquivos já baixados não são apagados.

## Segurança

- A configuração pode conter token de sessão: não compartilhe a pasta do perfil nem backups dela (veja [[Configuracao]]).
- Em relatos de erro, use a saída de `qobuz-dl doctor`, que mascara segredos, e revise antes de colar.
- Se o login parar de funcionar após trocar a senha ou após muito tempo, rode `qobuz-dl login --relogin`.
- Erros de região/plano (álbum indisponível no país ou acima do plano) não são erro de login; veja [[Solucao-de-problemas]].

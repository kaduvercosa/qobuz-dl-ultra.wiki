# qobuz-dl-ultra

Ferramenta de linha de comando para baixar e organizar áudio do Qobuz em MP3 320 ou FLAC Lossless e Hi-Res. Funciona em computadores, servidores/NAS e, com limitações próprias do iOS, no a-Shell. É necessária uma assinatura ativa do Qobuz; o projeto é independente e não tem afiliação com o serviço.

## Comece

```bash
python -m pip install qobuz-dl-ultra
qobuz-dl login
qobuz-dl dl "<URL do Qobuz>"
```

Veja [[Instalação]] para PyPI, código-fonte, Docker e extras. [[Primeiros passos]] explica autenticação e configuração inicial.

## Recursos documentados

- Downloads de álbuns, faixas, artistas e playlists; busca interativa, processamento em lote, fila e filtros. Consulte [[Comandos]].
- O mapa das funcionalidades do projeto, agrupadas por fluxo de uso, está em [[Recursos]].
- Configuração de qualidade, formatos de nomes, contas, proxy, rede e segurança em [[Configuração]].
- Variáveis de pastas e faixas, regras e exemplos de templates em [[Templates]].
- Tags, letras sincronizadas e traduções, capas verificadas e ferramentas retroativas: [[Tags e capas]] e [[Letras]].
- Catálogo local, scan, favoritos, organização, duplicatas e recuperação: [[Biblioteca]].
- Instalação no iPhone/iPad, escolha da pasta, iCloud e Atalhos: [[iOS e a-Shell]].
- Integrações, importação/exportação de playlists, notificações e automações: [[Comandos]] e [[Eventos e hooks]].
- Guia Docker com requisitos, volumes persistentes, primeira execução e credenciais: [[Docker]].
- Diagnóstico e problemas comuns: [[Solução de problemas]].
- Ambiente de desenvolvimento e testes: [[Desenvolvimento]].

## Referências detalhadas do repositório

Estas páginas aprofundam áreas que mudam com mais frequência e complementam os guias desta wiki:

- [Lista de funcionalidades](https://github.com/kaduvercosa/qobuz-dl-ultra/blob/master/docs/FUNCIONALIDADES.md), [referência CLI](https://github.com/kaduvercosa/qobuz-dl-ultra/blob/master/docs/COMANDOS.md) e [modelos de nomes](https://github.com/kaduvercosa/qobuz-dl-ultra/blob/master/docs/TEMPLATES.md).
- [Modo interativo, espaço em disco e cache](https://github.com/kaduvercosa/qobuz-dl-ultra/blob/master/docs/MODO_INTERATIVO.md), [eventos e hooks](https://github.com/kaduvercosa/qobuz-dl-ultra/blob/master/docs/EVENTOS_E_HOOKS.md) e [Atalhos do iOS](https://github.com/kaduvercosa/qobuz-dl-ultra/blob/master/docs/IOS_ATALHO.md).
- [Biblioteca local](https://github.com/kaduvercosa/qobuz-dl-ultra/blob/master/docs/BIBLIOTECA.md), [OAuth](https://github.com/kaduvercosa/qobuz-dl-ultra/blob/master/docs/AUTH_OAUTH.md) e [desenvolvimento](https://github.com/kaduvercosa/qobuz-dl-ultra/blob/master/docs/DESENVOLVIMENTO.md).

## Limites importantes

Downloads exigem login e acesso à rede. Opções que dependem de FFmpeg, Pillow, `fpcalc` ou extras Python só funcionam quando os requisitos correspondentes estão instalados. O iOS pode suspender a-Shell em segundo plano; o app não mantém downloads longos ativo fora das restrições do sistema. Os Atalhos e caminhos externos não sincronizam automaticamente a configuração ou credenciais entre dispositivos.

## Projetos relacionados

- [Repositório do qobuz-dl-ultra](https://github.com/kaduvercosa/qobuz-dl-ultra)
- [tidal-dl-ultra](https://github.com/kaduvercosa/tidal-dl-ultra), projeto irmão
- [ultra-core](https://github.com/kaduvercosa/ultra-core), núcleo compartilhado

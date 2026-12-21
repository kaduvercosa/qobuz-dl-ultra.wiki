# qobuz-dl-ultra

Ferramenta de linha de comando para baixar e organizar áudio do Qobuz em MP3 320 ou FLAC Lossless e Hi-Res. Funciona em computadores, servidores/NAS e, com limitações próprias do iOS, no a-Shell. É necessária uma assinatura ativa do Qobuz; o projeto é independente e não tem afiliação com o serviço.

## Comece

```bash
pip install qobuz-dl-ultra
qobuz-dl login
qobuz-dl dl "https://play.qobuz.com/album/..."
```

- Instalação por sistema: [[Instalação-por-dispositivo]] e [[Instalação]]
- Login, token e conta: [[Login-e-conta]]
- Todos os comandos: [[Comandos]]
- Configuração e perfis: [[Configuração]]

## Recursos

- Download paralelo e retomável de faixas, álbuns, playlists, artistas, gravadoras, gêneros, favoritos e compras.
- Interface interativa no terminal (`fun`), busca, streaming, fila persistente, histórico e estatísticas.
- Tags, capas, encartes, letras sincronizadas, COMMENT com qualidade real e verificação de integridade.
- Biblioteca local com scan, organização, deduplicação, retag, reparo e conversão.
- Links `qobuz://`, `qobuz-dl://` e `udl://`, além do orquestrador [[Orquestrador-udl]].

## Guias

- [[Qualidade-real]]
- [[Biblioteca-e-templates]]
- [[Desempenho-e-paralelismo]]
- [[Inspect-COMMENT-e-links]]
- [[Home-e-terminal]]
- [[Python-3.10-a-3.15]]
- [[Canary-e-CI]]
- [[Estado-master-e-PyPI]]
- [[Solução-de-problemas]]

> Use apenas com a sua conta e respeite os termos do Qobuz e os direitos autorais. Não compartilhe credenciais ou tokens.

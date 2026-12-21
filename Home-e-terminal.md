# qobuz-dl-ultra

**qobuz-dl-ultra** é um downloader de linha de comando para o Qobuz, escrito em Python, que baixa álbuns, faixas, playlists e discografias com a sua conta, organizando os arquivos com tags completas, capas e letras. Ele foi feito para ser rápido, retomável e seguro para bibliotecas grandes.

> ⚠️ Use apenas com a sua própria conta e respeite os termos do serviço e os direitos dos artistas. Baixe somente conteúdo que você tem direito de acessar.

## Começo rápido

```bash
pip install qobuz-dl-ultra
qobuz-dl login
qobuz-dl dl "https://play.qobuz.com/album/..."
```

1. Instale pelo PyPI (veja [[Instalacao-por-dispositivo]] para Windows, macOS, Linux, Android/Termux e outros).
2. Faça login uma vez (veja [[Login-e-conta]]).
3. Cole um link de álbum, faixa, playlist ou artista e baixe.

Sem argumentos, `qobuz-dl fun` abre a interface interativa no terminal; veja [[Comandos]].

## O que ele faz

- Baixa em MP3 320 ou FLAC Hi-Res até 24-bit/192 kHz, conforme o seu plano e a disponibilidade do álbum (veja [[Qualidade-real]]).
- Baixa várias faixas em paralelo, retoma downloads interrompidos e pula o que já está íntegro (veja [[Desempenho-e-paralelismo]]).
- Nomeia pastas e arquivos por templates, embute capa e letras e grava tags completas (veja [[Biblioteca-e-templates]]).
- Inspeciona links e arquivos locais, gera links `qobuz://`/`udl://` e diagnostica a biblioteca (veja [[Inspect-COMMENT-e-links]]).
- Organiza, verifica, repara e deduplica uma biblioteca existente, sempre com `--dry-run` antes (veja [[Biblioteca-e-templates]]).
- Funciona sozinho ou como parte do orquestrador **udl**, junto com o tidal-dl-ultra (veja [[Orquestrador-udl]]).

## Documentação nesta wiki

| Página | Assunto |
|---|---|
| [[Instalacao-por-dispositivo]] | Instalação em cada sistema e dispositivo |
| [[Login-e-conta]] | Login, token, perfis e segurança da conta |
| [[Comandos]] | Todos os comandos e opções principais |
| [[Configuracao]] | Arquivo de configuração, chaves e variáveis de ambiente |
| [[Qualidade-real]] | Qualidades, Hi-Res e o que realmente foi baixado |
| [[Biblioteca-e-templates]] | Templates, organização, reparo e duplicados |
| [[Desempenho-e-paralelismo]] | Workers, retomada e gargalos |
| [[Inspect-COMMENT-e-links]] | Inspect, tag COMMENT e links especiais |
| [[Orquestrador-udl]] | Uso junto com o tidal-dl-ultra via udl |
| [[Python-3.10-a-3.15]] | Versões do Python suportadas |
| [[Canary-e-CI]] | Testes automáticos e monitoramento da API |
| [[Estado-master-e-PyPI]] | PyPI ou master: qual instalar |
| [[Solucao-de-problemas]] | Erros comuns e como resolver |

## Ajuda e problemas

- Rode `qobuz-dl doctor` para um diagnóstico local.
- Consulte [[Solucao-de-problemas]] antes de abrir uma issue.
- Abra issues em https://github.com/kaduvercosa/qobuz-dl-ultra/issues sem colar tokens ou senhas.

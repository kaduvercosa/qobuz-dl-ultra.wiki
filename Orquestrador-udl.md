# Orquestrador udl

O **udl** (ultra-dl) é o orquestrador que une o qobuz-dl-ultra e o tidal-dl-ultra em um único comando. Em vez de lembrar qual ferramenta usar para cada serviço, você cola qualquer link suportado e o udl despacha para o downloader certo, com fila, histórico e biblioteca compartilhados.

```bash
udl dl "https://play.qobuz.com/album/..."
udl dl "https://tidal.com/browse/album/..."
udl dl "udl://qobuz/album/..."
```

## Como funciona

1. O udl identifica o serviço pelo link (`play.qobuz.com`, `tidal.com`, `qobuz://`, `tidal://` ou `udl://`; veja [[Inspect-COMMENT-e-links]]).
2. Chama o downloader correspondente (qobuz-dl-ultra ou tidal-dl-ultra) com o perfil e a qualidade configurados para aquele serviço.
3. Registra o resultado na fila e no histórico comuns, para você acompanhar tudo em um lugar só.

Cada serviço mantém seu próprio login e configuração: o udl não mistura credenciais. Veja [[Login-e-conta]] e [[Configuracao]].

## Comandos principais

```bash
udl login qobuz        # login no serviço indicado
udl login tidal
udl dl <link>          # baixa de qualquer serviço suportado
udl search <termo>     # busca nos serviços configurados
udl queue list         # fila compartilhada
udl history            # histórico compartilhado
udl doctor             # diagnóstico dos dois downloaders
```

Opções como `--quality`, `--workers` e `--perfil` são repassadas ao downloader do serviço; o significado é o mesmo de [[Comandos]].

## Quando usar o udl ou o qobuz-dl direto

| Situação | Use |
|---|---|
| Só Qobuz, scripts existentes | `qobuz-dl` direto |
| Qobuz e TIDAL na mesma biblioteca | `udl` |
| Links misturados em um arquivo/lista | `udl dl --file links.txt` |
| Recurso específico de um serviço | comando direto do serviço |

## Biblioteca compartilhada

Apontando os dois serviços para a mesma pasta e os mesmos templates (veja [[Biblioteca-e-templates]]), álbuns do Qobuz e do TIDAL ficam lado a lado, e as operações de organização, verificação e deduplicação enxergam a coleção inteira. A tag `COMMENT` registra a fonte de cada arquivo (veja [[Inspect-COMMENT-e-links]]).

## Problemas

- Link não reconhecido: confira o formato em [[Inspect-COMMENT-e-links]] e atualize os dois pacotes.
- Erro de login em um serviço: `udl login <serviço>` ou o login direto (veja [[Login-e-conta]]).
- Diagnóstico geral: `udl doctor`; depois [[Solucao-de-problemas]].

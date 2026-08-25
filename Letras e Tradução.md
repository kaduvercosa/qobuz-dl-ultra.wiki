# Letras e Tradução

Um dos subsistemas mais elaborados do projeto.

## As quatro fontes, em cascata

| # | Fonte | Requer | Traz timestamps |
|---|---|---|---|
| 1 | **Letras nativas do Qobuz** | assinatura | sim, linha a linha |
| 2 | **Tradução do Qobuz** | disponibilidade no álbum | sim |
| 3 | **[LRCLIB](https://lrclib.net/)** | nada — gratuito, sem API key | sim |
| 4 | **Genius** | token de API + pacote `lyricsgenius` | não |

A cascata para na primeira fonte que responde. As letras do Qobuz são preferidas porque vêm com **marcação de tempo real**, permitindo gerar `.lrc` genuinamente sincronizado em vez de texto simples.

O Genius é fallback de último recurso: cobre um catálogo enorme, mas entrega texto sem sincronização.

---

## O `.lrc` bilíngue

Quando existem original **e** tradução, o programa monta um `.lrc` bilíngue de verdade:

1. Interpreta os dois arquivos `.lrc`.
2. Casa as linhas pelas **marcações de tempo**.
3. Intercala original e tradução preservando a sincronização.

O resultado é a letra original e a tradução aparecendo juntas, no tempo certo, no seu player.

O idioma é definido por `lyrics_translation_lang` no `config.ini` — o assistente gera `pt` como padrão.

---

## Onde as letras vão

| Flag | Efeito |
|---|---|
| *(padrão)* | embute nas tags **e** salva `.lrc` externo |
| `--no-lrc-files` | não salva arquivos `.lrc` |
| `--no-embed-lyrics` | não embute nas tags; salva apenas `.lrc`/`.txt` |
| `--no-lyrics` | desliga letras completamente nesta sessão |

Chaves equivalentes no `config.ini`: `fetch_lyrics`, `embed_lyrics`, `no_lrc_files`.

### Qual escolher

**Letras embutidas** viajam com o arquivo — sobrevivem a mover, copiar e sincronizar. Mas cada mudança exige reescrever o arquivo de áudio.

**Arquivos `.lrc`** são editáveis sem tocar no áudio e são o que a maioria dos players desktop e apps de karaokê esperam. Podem se perder se você mover só os arquivos de música.

O padrão faz os dois, o que é a escolha segura.

---

## Retro-marcação

Aplicar letras em arquivos que **já estão em disco**:

```bash
qobuz-dl lyrics
qobuz-dl lyrics "/caminho/da/musica"
```

Como funciona:

1. Escaneia a pasta em busca de arquivos de áudio.
2. Recupera o **ID da faixa do Qobuz** gravado nas tags de cada arquivo.
3. **Inspeciona as letras existentes** antes de agir.
4. Busca nas fontes e injeta.

O passo 3 é o que evita o pior cenário: substituir uma letra sincronizada boa por uma versão de texto simples. O módulo compara o que já está lá com o que buscou e decide.

> Isso depende do ID da faixa estar nas tags. Se você baixou com `--no-album-url-tag` ou tags de identificação desligadas, a retro-marcação não tem como saber qual faixa é.

### Automático, vigiando a pasta

```bash
qobuz-dl --watch "/media/hd/musica"
```

Usa `watchdog` para monitorar a pasta e rodar a retro-marcação **sempre que novos arquivos de áudio aparecerem**. Fica em execução até você interromper.

Útil quando você baixa de várias fontes e quer que tudo receba letras sem intervenção. Veja [[Automação]] para rodar isso como serviço.

---

## Token do Genius

Opcional. Sem ele, a cascata usa Qobuz + LRCLIB, que já cobre bastante.

1. Crie um cliente de API em [genius.com/api-clients](https://genius.com/api-clients).
2. Copie o **Client Access Token**.
3. Informe no `qobuz-dl -r`, ou defina `genius_token` no `config.ini`.

Requer o pacote `lyricsgenius` instalado. Se ele não estiver presente, a fonte é simplesmente ignorada — sem erro.

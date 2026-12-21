# Estado, master e PyPI

Há duas formas de instalar o qobuz-dl-ultra: pelo PyPI, com versões numeradas e testadas, ou direto da branch `master` do GitHub, com as correções mais recentes. Esta página explica a diferença e ajuda a escolher.

## PyPI (recomendado para a maioria)

```bash
pip install qobuz-dl-ultra
pip install --upgrade qobuz-dl-ultra
```

- Versões numeradas (ex.: `1.4.2`), com notas de lançamento.
- Passou pelo CI completo e pelo canary antes de publicar.
- Atualização controlada: você decide quando subir de versão.
- É a forma recomendada em [[Instalacao-por-dispositivo]].

Veja a versão instalada e se há atualização:

```bash
qobuz-dl version
qobuz-dl update --check
```

## master (correções mais recentes)

```bash
pip install "git+https://github.com/kaduvercosa/qobuz-dl-ultra.git@master"
```

- Recebe correções assim que são mescladas, antes da próxima versão do PyPI.
- Útil quando a API muda e o canary aponta problema (veja [[Canary-e-CI]]).
- Pode conter mudanças em andamento; o CI roda a cada commit, mas o risco é maior que o do PyPI.
- Para voltar ao PyPI: `pip install --force-reinstall qobuz-dl-ultra`.

## Qual escolher?

| Situação | Escolha |
|---|---|
| Uso normal, biblioteca grande | PyPI |
| Erro novo após mudança da API | master, até sair a correção no PyPI |
| Testar um recurso recém-anunciado | master |
| Servidor/automação estável | PyPI com versão fixada |

Fixar versão em automação:

```bash
pip install "qobuz-dl-ultra==1.4.2"
```

## Como saber o estado do projeto

- **Selos no README**: CI, canary e versão do PyPI (veja [[Canary-e-CI]]).
- **Releases**: notas de cada versão no GitHub e no PyPI.
- **Issues**: problemas conhecidos e pedidos de recurso.
- **`qobuz-dl doctor`**: diagnóstico local da sua instalação (veja [[Comandos]]).

Se algo quebrou depois de atualizar, volte uma versão e abra uma issue com a saída do `doctor` (sem tokens; veja [[Login-e-conta]]).

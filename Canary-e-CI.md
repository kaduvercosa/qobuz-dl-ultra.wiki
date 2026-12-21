# Canary e CI

O `qobuz-dl-ultra` é mantido com testes automáticos que rodam a cada mudança (CI) e com um **canary**: um teste periódico que verifica se o serviço continua respondendo como esperado. Esta página explica o que cada um faz e como interpretar os resultados.

## O que é o canary

"Canary" (canário) é um alarme antecipado. Em intervalos regulares, um fluxo automático:

1. Faz chamadas leves e públicas à API (sem baixar música e sem
   conta);
2. Confere se as respostas têm o formato esperado (campos, tipos e
   códigos de status);
3. Se algo mudou, abre um alerta para o mantenedor investigar antes
   que os usuários percebam.

O canary **não** usa credenciais de usuários, **não** baixa faixas e **não** contorna limites: ele só observa a saúde pública do serviço.

## O que o CI testa

A cada push e pull request, o CI (integração contínua) roda:

- **Testes unitários**: parsers de link, templates, tags, qualidade
  real, fila e retomada de downloads;
- **Testes de integração simulados**: respostas gravadas da API, sem
  rede real, para garantir comportamento estável;
- **Lint e formatação**: estilo de código consistente;
- **Matriz de versões**: o pacote é testado em várias versões do
  Python (veja [Python 3.10 a 3.15](Python-3.10-a-3.15));
- **Build do pacote**: garante que o wheel/sdist gerado instala e o
  comando `qobuz-dl-ultra --version` responde.

## Como ler os selos (badges)

No README do repositório há selos de status:

| Selo | Significado |
| --- | --- |
| CI verde | Todos os testes passaram na última execução |
| CI vermelho | Algum teste falhou; veja a aba Actions |
| Canary verde | A API pública respondeu como esperado |
| Canary vermelho | Mudança detectada na API; investigação em andamento |
| PyPI | Versão mais recente publicada (veja [Estado, master e PyPI](Estado-master-e-PyPI)) |

## Se o canary ficar vermelho

1. **Não entre em pânico**: geralmente é uma mudança de formato na
   API que exige ajuste no cliente.
2. Veja as [issues](https://github.com/kaduvercosa/qobuz-dl-ultra/issues)
   abertas: provavelmente já há uma sobre o assunto.
3. Evite atualizar no meio de um download importante; aguarde a
   correção ou volte para a versão anterior com
   `pip install qobuz-dl-ultra==<versão>`.
4. Se você usa a versão `master`, atualize com frequência: correções
   chegam primeiro lá (veja [Estado, master e PyPI](Estado-master-e-PyPI)).

## Para contribuidores

- Rode os testes localmente antes de abrir o pull request:

```bash
pip install -e .[dev]
pytest
```

- Testes que dependem de rede devem ser marcados e simulados; o CI
  principal não faz chamadas reais à API.
- Mudanças no formato de resposta da API devem vir acompanhadas de
  fixtures atualizadas e, se possível, de um novo caso no canary.

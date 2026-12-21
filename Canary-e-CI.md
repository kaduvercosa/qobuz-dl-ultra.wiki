# Canário e CI

## Canário da API do Qobuz

Workflow `canary.yaml`: roda todo dia às 09:00 UTC (~06:00 em Brasília) e
também pelo botão manual (workflow_dispatch). Dois health-checks:

1. `tools/canary_check.py` — extração de app_id/secrets do bundle (sem
   conta);
2. `tools/canary_check_busca.py` — login real + busca + metadata de álbum,
   usando secrets do repositório (conta separada recomendada).

Se qualquer um falhar, o workflow tenta e-mail de alerta (SMTP via
secrets de e-mail do repositório — o alerta só chega se esses secrets
estiverem válidos) além da notificação de Actions do GitHub, se ligada
nas suas configurações. Não trate a ausência de e-mail como prova de que
o canário passou: confira a aba Actions.
Falha do canário normalmente significa que o Qobuz mudou algo do lado de
fora (HTML de login, bundle.js ou formato da resposta). Nunca cole token ou
cookie em issue/chat para depurar: só método, caminho sem query e nomes de
campos.

## CI e qualidade (bloqueantes)

- **Testes**: pytest em Python 3.10–3.15 (Ubuntu) + 3.13 (macOS), com
  JUnit XML; cobertura com piso de **84%** bloqueando.
- **Ruff**: `ruff check .` + `ruff format --check .` no repositório inteiro.
- **mypy**: `python_version = 3.10` no `pyproject.toml`, com
  `mypy-baseline.txt` obrigatório no CI — erro novo derruba, e baseline
  ausente também falha (não gera um novo e passa).
- **Vulture**: código sem uso na confiança 80 bloqueia (`qualidade.yml`,
  também semanal); falso positivo vai para `tools/vulture_whitelist.py`.
- **pip-audit** e Dependabot sem auto-merge.

Merge só com tudo correto: CI verde, apontamentos de review (incl.
devin-ai) resolvidos ou provados sem defeito e conflitos resolvidos e
revalidados. Release nova usa só as notas do changelog automático do
GitHub, sem descrição manual; publicação (tag/PyPI) é decisão separada do
merge, e o workflow confere tag × `__version__` antes de publicar.

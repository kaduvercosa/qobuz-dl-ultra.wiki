# Canário e CI

## Canário da API do Qobuz

Workflow `canary.yaml`: roda todo dia às 09:00 UTC (~06:00 em Brasília) e
também pelo botão manual (workflow_dispatch). Dois health-checks:

1. `tools/canary_check.py` — extração de app_id/secrets do bundle (sem
   conta);
2. `tools/canary_check_busca.py` — login real + busca + metadata de álbum,
   usando secrets do repositório (conta separada recomendada).

Se qualquer um falhar, o workflow tenta e-mail de alerta (SMTP via
secrets de e-mail do repositório) além da notificação de Actions do
GitHub, se ligada nas suas configurações. **Pendência conhecida: os
secrets de e-mail do CI estão inválidos**, então o alerta por e-mail
não chega até o dono corrigi-los. Não trate a ausência de e-mail como
prova de que o canário passou: confira a aba Actions. O `canary.yaml`
melhorado (falha abre/reusa issue automática de alerta, sem depender
de secret de e-mail, e e-mail como camada opcional com
`continue-on-error`) já está em `.github/workflows/`; os modelos
coláveis e o estado de cada um ficam em `docs/ci-colavel/`.
Falha do canário normalmente significa que o Qobuz mudou algo do lado de
fora (HTML de login, bundle.js ou formato da resposta). Nunca cole token ou
cookie em issue/chat para depurar: só método, caminho sem query e nomes de
campos.

## CI e qualidade (bloqueantes)

- **Testes**: pytest em Python 3.10–3.15 (Ubuntu) e 3.10/3.13
  (Windows) em PR/push, com JUnit XML; cobertura com piso de **84%**
  bloqueando. **macOS 3.10/3.13 roda só no schedule semanal e no
  `workflow_dispatch` manual** (decisão de 2026-12-22: a fila macOS
  arm64 escassa cancelava job sem runner; em PR/push os jobs macOS são
  pulados). O CI Windows/macOS entrou de verdade em 2026-12-21/22
  (PR #84 mergeado verde) e expôs/corrigiu falhas reais de caminho do
  Windows. **ffmpeg e os testes de áudio real rodam só em 1 job**
  (Ubuntu/Python 3.12, `QOBUZ_REQUIRE_REAL_TOOLS=1` só nele); nos
  demais jobs os testes de áudio real são pulados e o resto da suíte é
  igual. Há ainda CI arm64 semanal (`arm64-semanal.yml`,
  `ubuntu-24.04-arm` / Python 3.13) em `.github/workflows/`.
- **Ruff unificado** (master, 2026-12-24): um arquivo só,
  `.github/workflows/ruff.yml`, absorveu o antigo `ruff-autofix.yml`
  (removido). Em push/PR (e no disparo manual sem corrigir) o job
  `conferir` (`Ruff lint + format`, só leitura) roda
  `ruff check .` + `ruff format --check .` no repositório inteiro,
  bloqueante; para corrigir automaticamente, dispare o workflow
  **Ruff** manualmente com `corrigir: true` — o job `corrigir` ordena
  os imports (`ruff check --select I --fix`), aplica
  `ruff check . --fix` e `ruff format .` e commita na branch de onde
  foi disparado.
- **mypy**: `python_version = 3.10` no `pyproject.toml`, com
  `mypy-baseline.txt` obrigatório no CI — erro novo derruba, e baseline
  ausente também falha (não gera um novo e passa).
- **Vulture**: código sem uso na confiança 80 bloqueia (`qualidade.yml`,
  também semanal); falso positivo vai para `tools/vulture_whitelist.py`.
- **pip-audit** (ignorando só a CVE-2026-137940 do Pillow/ImageMath,
  sem correção publicada; remover o `--ignore-vuln` quando sair) e
  Dependabot sem auto-merge. As labels `dependencies`/
  `github-actions`/`python` foram criadas nos três repositórios ultra
  em 2026-12-24 e voltaram aos dois blocos do `dependabot.yml`; o par
  a-Shell inteiro (`constraints-ashell.txt` +
  `requirements-ashell.txt`) fica fora da varredura pip — excluir só
  as constraints fazia o Dependabot abortar a atualização inteira
  ("references excluded file"), e bump automático em qualquer um dos
  dois desfaz o propósito (versões observadas/validadas no aparelho);
  `pyproject.toml` e `requirements.txt` continuam atualizados
  normalmente (piso do `tomli` em `>=2.5.0` só no Python < 3.11, nos
  dois sincronizados). `actions/checkout` está na **v7** nos
  workflows (inclusive `publicar-wiki.yml`) e nos modelos coláveis.
- **Codecov**: slug literal `kaduvercosa/qobuz-dl-ultra` no
  `codecov.yml` (era a expressão de template não expandida), meta
  project de 84% mantida sem baixar (suíte local mediu 84,26% em
  2026-12-24, sem ffmpeg) e modelos `docs/ci-colavel/` completos e
  idênticos aos workflows ativos.
- **Testes sem flaky de demora/nomes**: fixture autouse no
  `tests/conftest.py` isola o vigia de demora entre testes e o motivo
  do orçamento de nomes é determinístico (sem singular/plural conforme
  o relógio nem motivo vazio no Windows).

Merge só com tudo correto: CI verde, apontamentos de review (incl.
devin-ai) resolvidos ou provados sem defeito e conflitos resolvidos e
revalidados. Release nova usa só as notas do changelog automático do
GitHub, sem descrição manual; publicação (tag/PyPI) é decisão separada do
merge, e o workflow confere tag × `__version__` antes de publicar.

## Desenvolvimento

```bash
git clone https://github.com/kaduvercosa/qobuz-dl-ultra.git
cd qobuz-dl-ultra
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements-dev.txt
```

`requirements-dev.txt` instala o projeto em modo editável e as dependências
de testes. Lint/tipagem completos: `pip install -e ".[dev-full]"`; testes
de propriedade são extra separado, `pip install -e ".[dev,propriedades]"`,
em ambiente compatível; recursos opcionais, extra `all` (veja
[[Instalação-por-dispositivo]]).

```bash
pytest -m "not slow"          # conjunto do CI, sem os testes lentos
pytest tests/unit/test_db.py  # arquivo específico
pytest -k playlist            # seleção pelo nome
pytest -x -q                  # para no primeiro erro
pytest -n auto                # paraleliza no computador, não no a-Shell
pytest --cov=qobuz_dl --cov-report=term-missing
ruff check .
mypy qobuz_dl                 # no CI, com o baseline obrigatório (acima)
```

Os testes usam configuração temporária e rede simulada — não devem chamar
a API real do Qobuz. Confira o resultado completo do pytest, incluindo o
resumo final.

### a-Shell para desenvolvimento

`requirements-ashell.txt` fixa constraints do a-Shell e instala o checkout
editável com dependências de desenvolvimento — só dentro do a-Shell,
nunca em Linux, Docker, PyPI ou CI (`constraints-ashell.txt` reflete um
ambiente a-Shell específico):

```bash
python3 -m pip install -r requirements-ashell.txt
pytest -m "not slow"
```

Para uso normal, não instale dependências de desenvolvimento nem extras
desnecessários. No a-Shell, teste que excede o limite registra stacks em
`travamento.txt`; `QDL_TESTE_LIMITE_S=60` aumenta o limite e `0` desliga.

### Estrutura

- `qobuz_dl/cli/`: parser e despacho de comandos.
- `qobuz_dl/configuracao/`: opções, perfis, caminhos e validação.
- `qobuz_dl/downloads/`, `qobuz_dl/rede/`: pipeline de arquivos e HTTP.
- `qobuz_dl/tags/`, `qobuz_dl/letras/`: metadados, provedores e journals.
- `qobuz_dl/biblioteca/`: bancos, catálogo e operações da biblioteca.
- `qobuz_dl/auxiliares/`, `qobuz_dl/ui/`: fila, hooks, diagnóstico e interface.
- `tests/`: unitários, integração simulada e regressão.
- `docs/`: referência de comandos, eventos, formatos, iOS e desenvolvimento.

Antes de mexer em fluxos compartilhados com o tidal-dl-ultra via
ultra-core, leia `SKILL.md`, `docs/DESENVOLVIMENTO.md` e `CHANGELOG.md` no
repositório. Créditos: o repositório reconhece o projeto original qobuz-dl,
a reformulação de tags e goodies, o download segmentado e outros
colaboradores (atribuição completa no README); licença GPL-3.0, ferramenta
independente sem afiliação ao Qobuz.

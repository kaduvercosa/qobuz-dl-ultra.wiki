# Python 3.10 a 3.15

- Suporte declarado: `requires-python >= 3.10`, com classifiers de
  3.10 a 3.15 no `pyproject.toml`. O a-Shell do iPhone roda 3.13; 3.10
  é só o piso.
- Concorrência: `asyncio.TaskGroup` no Python 3.11+ via núcleo
  `ultra-core`, com caminho manual de reserva no 3.10 — sem erro em nenhuma
  versão suportada e com o mesmo contrato de cancelamento (Ctrl+C sai 130,
  sem tarefa órfã).
- Matriz de CI: 3.10, 3.11, 3.12, 3.13, 3.14 e **3.15** no Ubuntu e
  3.10/3.13 no Windows em PR/push; **macOS 3.10/3.13 só no schedule
  semanal e no manual** (fila macOS escassa cancelava job em PR).
  ffmpeg/áudio real só no job Ubuntu/Python 3.12 — veja
  [[Canário-e-CI]]. O Python 3.15 é final desde 2026-10-09 (PEP 790), então
  entra como versão comum, sem `allow-prereleases`.
- Dependências com marcadores por versão quando preciso (ex.: `tomli` só
  abaixo do 3.11 — piso `>=2.5.0` na publicado no PyPI (2.8.1 atual), com
  `pyproject.toml` e `requirements.txt` sincronizados; a 2.7.12 do
  PyPI declara o piso anterior — e `lyricsgenius` com teto abaixo do
  3.11).
- Ruff com `target-version = py310` e mypy com `python_version = 3.10`
  no `pyproject.toml` (o job do CI roda em 3.12 filtrando pelo baseline),
  para o código não usar sintaxe que quebre no 3.10.

Ao sair um Python novo: acrescentar à matriz do `tests.yml`, ao classifier
do `pyproject.toml` e a esta página, na mesma fatia — e só declarar suporte
depois do CI verde na versão nova.

Canário de Python futuro (publicado no PyPI; 2.8.1 atual): o workflow
`tests-python-novo.yml` roda só no semanal/manual provando 3.15t
free-threaded e 3.16-dev, sem declarar suporte novo; subprocesso
textual lê UTF-8 explícito e o filho recebe
`PYTHONIOENCODING=utf-8` (Windows cp1252 sem mojibake).

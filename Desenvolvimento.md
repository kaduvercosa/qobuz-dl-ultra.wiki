# Desenvolvimento

## Checkout e ambiente

```bash
git clone https://github.com/kaduvercosa/qobuz-dl-ultra.git
cd qobuz-dl-ultra
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements-dev.txt
```

`requirements-dev.txt` instala o projeto em modo editável e as dependências de testes. Para extras de lint/tipagem, use `pip install -e ".[dev-full]"`; para instalar recursos opcionais também, consulte o extra `all` em [[Instalação]]. O extra de testes de propriedade é separado: `pip install -e ".[dev,propriedades]"` em ambiente compatível.

## Testes e qualidade

```bash
pytest -m "not slow"          # conjunto usado pelo CI, exclui testes lentos
pytest tests/unit/test_db.py  # arquivo específico
pytest -k playlist            # seleciona pelo nome
pytest -x -q                  # para no primeiro erro
pytest -n auto                # paraleliza em computador, não no a-Shell
pytest --cov=qobuz_dl --cov-report=term-missing
ruff check .
mypy qobuz_dl
```

Os testes usam configuração temporária e respostas de rede simuladas. Eles não devem chamar a API real do Qobuz. Verifique o resultado completo do pytest, incluindo o resumo final.

## a-Shell para desenvolvimento

O arquivo `requirements-ashell.txt` fixa constraints específicas do a-Shell e instala o checkout em modo editável com dependências de desenvolvimento. Use-o apenas dentro do a-Shell:

```bash
python3 -m pip install -r requirements-ashell.txt
pytest -m "not slow"
```

Não use `constraints-ashell.txt` em Linux, Docker, PyPI ou CI; ele reflete versões presentes num ambiente a-Shell específico. Para uso normal do aplicativo, não instale dependências de desenvolvimento ou extras desnecessários; veja [[iOS e a-Shell]]. No a-Shell, testes que excedem o limite registram stacks em `travamento.txt`; `QDL_TESTE_LIMITE_S=60` aumenta o limite e `0` o desliga.

## Estrutura

- `qobuz_dl/cli/`: parser e despacho de comandos.
- `qobuz_dl/configuracao/`: opções, perfis, caminhos e validação.
- `qobuz_dl/downloads/`, `qobuz_dl/rede/`: pipeline de arquivos e HTTP.
- `qobuz_dl/tags/`, `qobuz_dl/letras/`: metadados, provedores e journals.
- `qobuz_dl/biblioteca/`: bancos, catálogo e operações da biblioteca.
- `qobuz_dl/auxiliares/`, `qobuz_dl/ui/`: fila, hooks, diagnóstico e interface.
- `tests/`: testes unitários, de integração simulada e regressão.
- `docs/`: referência de comandos, eventos, formatos, iOS e desenvolvimento.

O projeto usa o núcleo compartilhado [ultra-core](https://github.com/kaduvercosa/ultra-core) com o tidal-dl-ultra. Leia [`SKILL.md`](https://github.com/kaduvercosa/qobuz-dl-ultra/blob/master/SKILL.md), [`docs/DESENVOLVIMENTO.md`](https://github.com/kaduvercosa/qobuz-dl-ultra/blob/master/docs/DESENVOLVIMENTO.md) e o [`CHANGELOG.md`](https://github.com/kaduvercosa/qobuz-dl-ultra/blob/master/CHANGELOG.md) antes de mexer em fluxos compartilhados.

## Créditos e licença

O repositório reconhece contribuições do projeto original qobuz-dl, da reformulação de tags e goodies, do download segmentado e de outros colaboradores. Consulte o README para atribuição completa. O software está sob GPL-3.0. É uma ferramenta independente, sem afiliação ao Qobuz; use de acordo com os termos do serviço e a legislação aplicável.

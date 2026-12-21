# Python 3.10 a 3.15

O qobuz-dl-ultra é testado e suportado do Python 3.10 ao 3.15. Esta página explica o que isso significa na prática e como resolver problemas de versão.

## Versões suportadas

| Python | Situação |
|---|---|
| 3.9 e anteriores | Não suportado |
| 3.10 | Suportado (mínimo) |
| 3.11 | Suportado |
| 3.12 | Suportado |
| 3.13 | Suportado |
| 3.14 | Suportado |
| 3.15 | Suportado (testado no CI quando disponível) |

O CI roda a suíte de testes nessa matriz a cada mudança (veja [[Canary-e-CI]]), e o pacote no PyPI declara `requires-python >=3.10`.

## Conferir a sua versão

```bash
python3 --version
qobuz-dl version
qobuz-dl doctor
```

O `doctor` mostra qual Python está executando o qobuz-dl-ultra e avisa se algo estiver fora do suportado.

## Problemas comuns

### "requires a different Python" ao instalar

Seu Python é anterior ao 3.10. Instale uma versão mais nova (veja [[Instalação-por-dispositivo]]) ou use `pipx` com um Python específico:

```bash
pipx install --python python3.12 qobuz-dl-ultra
```

### Vários Pythons na máquina

É comum ter `python`, `python3` e versões de gerenciadores (pyenv, conda, Homebrew) ao mesmo tempo. Instale com o mesmo interpretador que vai executar:

```bash
python3.12 -m pip install qobuz-dl-ultra
python3.12 -m qobuz_dl_ultra --version
```

### Python muito novo e dependência sem wheel

Logo após o lançamento de uma versão nova do Python, alguma dependência pode ainda não ter wheel pronta e tentar compilar. Se a instalação falhar por compilação, use a versão anterior do Python (ex.: 3.13 em vez de 3.15) até as dependências acompanharem, e acompanhe as issues do projeto.

### Ambiente gerenciado externamente (PEP 668)

Em Debian/Ubuntu recentes, `pip install` no sistema é bloqueado. Use `pipx` ou ambiente virtual, como em [[Instalação-por-dispositivo]].

## Atualizar

```bash
pip install --upgrade qobuz-dl-ultra   # ou: pipx upgrade qobuz-dl-ultra
```

Ao trocar de versão do Python, reinstale o pacote no novo interpretador; a configuração e o login são preservados (veja [[Configuração]]).

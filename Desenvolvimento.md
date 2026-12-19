# Desenvolvimento

## Rodar os testes

```bash
git clone https://github.com/kaduvercosa/qobuz-dl-ultra.git
cd qobuz-dl-ultra
pip install -r requirements-dev.txt
pytest -m "not slow"
```

Os testes nunca tocam a rede real. O guia completo (cobertura, qualidade, a-Shell) está em [`docs/DESENVOLVIMENTO.md`](https://github.com/kaduvercosa/qobuz-dl-ultra/blob/master/docs/DESENVOLVIMENTO.md).

## Como o projeto está organizado

- `qobuz_dl/`: o programa.
- `tests/`: a suíte de testes.
- `docs/`: documentação detalhada (comandos, biblioteca, eventos, iOS, modelos de nome).
- `tools/`: scripts de manutenção, como o gerador de changelog.
- [`SKILL.md`](https://github.com/kaduvercosa/qobuz-dl-ultra/blob/master/SKILL.md): guia geral do projeto, mantido a cada alteração.
- [`CHANGELOG.md`](https://github.com/kaduvercosa/qobuz-dl-ultra/blob/master/CHANGELOG.md): histórico de versões.

Código compartilhado com o tidal-dl-ultra (letras, tags, biblioteca, terminal) mora no [ultra-core](https://github.com/kaduvercosa/ultra-core). Mudou algo nele? Publique a nova versão do núcleo antes de depender dela.

## Créditos

- [vitiko98](https://github.com/vitiko98/qobuz-dl): criador do projeto original.
- [xwell](https://github.com/xwell/qobuz-dl): reformulação do mecanismo de tags e integração com os goodies.
- [catap](https://github.com/catap): patch de download segmentado.
- JosiahDanger: relatos de bugs e sugestões.
- Sorrow446 e DashLt: o módulo `qopy` da API, do projeto Qo-DL-Reborn.

## Aviso legal

Ferramenta desenvolvida para fins educacionais, sem afiliação ao Qobuz. Use apenas com a sua própria assinatura, para uso pessoal, e respeite os Termos de Serviço e as leis de direitos autorais do seu país. Licença: GPL-3.0.

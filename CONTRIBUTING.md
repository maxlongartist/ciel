# Como contribuir com o Ciel

Obrigado por contribuir! Este guia descreve o fluxo de issues, branches, testes e pull requests do projeto.

## Antes de começar

- Python 3.10+ (o CI usa 3.11).
- Crie um ambiente virtual e instale as dependências:

```bash
python -m venv venv

# Windows
venv\Scripts\activate.bat

# Linux/macOS
source venv/bin/activate

pip install -r requirements.txt
pip install pytest pytest-cov
```

- Leia o [README](README.md). Para detalhes de uma área específica, consulte a [documentação](docs/).

## Fluxo de contribuição

1. Para mudanças grandes, abra uma issue antes de começar (ou comente em uma existente). Para correções pequenas, pode abrir o PR direto.
2. Crie sua branch a partir de `dev`:

```bash
git fetch origin
git switch dev
git pull --ff-only
git switch -c fix/nome-curto
```

Use prefixos como `fix/`, `feat/`, `docs/`, `test/` ou `refactor/`.

3. Faça a menor mudança possível. Evite reformatação e alterações não relacionadas.
4. Adicione ou ajuste testes em `tests/`. Correção de bug deve ter teste de regressão; feature deve cobrir o comportamento principal.
5. Rode os testes que o CI roda:

```bash
pytest tests/ --tb=short -m "not slow"

# só a sua área
pytest tests/test_tools/ -q
```

6. Faça commits no estilo [Conventional Commits](https://www.conventionalcommits.org/), em português:

```text
fix(tools): corrige caminho do temp-log
feat(server): adiciona endpoint de saúde
docs: atualiza guia de testes
```

Um commit = uma mudança lógica. Explique o "por quê" no corpo quando não for óbvio.

7. Envie a branch e abra o PR **para `dev`** (não para `main`):

```bash
git push -u origin fix/nome-curto
gh pr create --base dev
```

Se você não tem acesso de escrita ao repositório, faça um fork, trabalhe nele e abra o PR mirando a branch `dev` do repositório principal.

No PR, preencha o template e relacione a issue, por exemplo `Closes #12`. O CI precisa ficar verde.

## O que esperamos de um PR

- Base `dev` e diff focado.
- Testes novos ou atualizados.
- CI verde.
- Descrição com o que mudou, por quê e como testar.
- Nenhum segredo, config local ou arquivo gerado.

Não faça merge do próprio PR.

## Revisão

- Responda aos comentários e resolva as conversas conforme ajustar.
- Correções de revisão entram como novos commits na mesma branch.
- PRs pequenos são revisados mais rápido.

## Issues

Use os templates disponíveis. Em bugs, inclua passos para reproduzir, comportamento esperado e ambiente (SO, Python, perfil nuvem/local). Issues com a label `good first issue` são boas para começar.

## Padrões do projeto

- Código e mensagens em português, salvo em APIs/bibliotecas.
- Tools em `tools/` seguem o contrato `run(...) -> str` (ou `dict` quando documentado).
- Testes usam pytest e não devem depender de Ollama, rede ou credenciais reais; use mocks e marque com `@pytest.mark.slow` quando precisar.
- Não versione `ciel_config.json`, `.ciel-secrets.json`, `agent_history.db`, `data/` nem `tools/temp/` — eles estão no `.gitignore`.
- O CI está em `.github/workflows/ci.yml`.

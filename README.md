# Cadastro de Pessoas

Projeto da disciplina Gestao da Qualidade de Software (UTFPR, Medianeira). E um cadastro de pessoas em Python, de console, que foi evoluindo ao longo do semestre: modularizacao, orientacao a objetos, analise estatica, testes automatizados e MySQL com Docker.

## Funcionalidades

Cadastrar, consultar, alterar, listar e analisar pessoas, por um menu no terminal. Os dados ficam em memoria durante a execucao.

## Tecnologias

Python, PyTest, PyLint, pre-commit, Radon, Git/GitHub, Docker e MySQL 8.4.

## Organizacao

- `src/`: codigo (`main.py` menu, `cadastro.py` regras, `pessoa.py` dados, `repositorio_pessoas*.py` armazenamento)
- `tests/`: testes automatizados
- `infra/`: `compose.yaml` e roteiro do MySQL com replicacao
- `.pylintrc`, `.pre-commit-config.yaml`, `pytest.ini`: configuracao das ferramentas
- `CONTRIBUTING.md`: como contribuir

## Preparar o ambiente

No PowerShell, na raiz do projeto:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
pre-commit install
```

## Executar

```powershell
python src/main.py
```

## Testes

```powershell
python -m pytest -v
```

## Docker e MySQL

```powershell
docker compose -f infra/compose.yaml up -d
```

Sobe o MySQL principal (porta 3307) e a replica (3308). A replicacao e configurada seguindo o [laboratorio da Aula 11](infra/LABORATORIO.md). A aplicacao usa o repositorio em memoria; o `RepositorioPessoasMySQL` foi feito na Aula 12, por Pull Request, no repositorio do par: https://github.com/GuilhermeNestor/GQS

## Qualidade

O PyLint (`python -m pylint src`) e o PyTest rodam a cada commit pelo pre-commit. A complexidade foi medida com Radon (`radon cc src -s`). Os commits seguem o padrao `feat:`, `fix:`, `refactor:`, `test:`, `chore:` e `docs:`.

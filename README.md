# Ciência de Dados - Portfólio de Atividades

**Nome:** Marcos Paulo Santos Bento da Silva
**Matrícula:** 20250060659
**Instituição:** UFRN

Repositório com as atividades e os notebooks da disciplina de Ciência de Dados, organizados por unidade.

## Sumário de Atividades

### Unidade 02

Notebooks em [`unidade-2/notebooks/`](unidade-2/notebooks/):

| Nº | Atividade | Tema |
|----|-----------|------|
| 01 | `01-teste1.ipynb` | Teste inicial |
| 07 | `07-inferencia-estatistica` | Inferência estatística |
| 08 | `08-testes-parametricos` | Testes paramétricos |
| 09 | `09-testes-nao-parametricos` | Testes não paramétricos |
| 10 | `10-regressao-linear.ipynb` | Regressão linear simples e múltipla, erro de treino × validação, validação cruzada com teste cego, diagnóstico por resíduos e regularização (Ridge, Lasso, ElasticNet), com a base California Housing |

#### Bases de dados

Arquivos em [`unidade-2/data/`](unidade-2/data/):

- `california_housing.csv`
- `imoveis_sao_paulo.csv`
- `iris.csv`
- `mtcars.csv`
- `penguins.csv`
- `sleep.csv`
- `titanic.csv`

## Estrutura do repositório

```
meu-repo-cd/
├── unidade-1/
├── unidade-2/
│   ├── data/            # bases de dados (CSV)
│   ├── notebooks/       # notebooks das atividades
│   ├── src/
│   ├── requirements.txt # dependências Python
│   └── README.md
├── unidade-3/
└── README.md
```

## Como executar

1. Clone o repositório e entre na pasta da unidade:

   ```bash
   git clone https://github.com/marcosilvadev22/meu-repo-cd
   cd meu-repo-cd/unidade-2
   ```

2. Crie e ative um ambiente virtual:

   ```powershell
   # Windows (PowerShell)
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1
   ```

   ```bash
   # Linux / macOS
   python3 -m venv .venv
   source .venv/bin/activate
   ```

3. Instale as dependências:

   ```bash
   pip install -r requirements.txt
   ```

4. Abra os notebooks em `notebooks/` (por exemplo, no VS Code ou no Jupyter) e selecione como kernel o Python do `.venv`.

> Os notebooks leem as bases a partir da pasta `data/`. Mantenha a estrutura de pastas ao executar.
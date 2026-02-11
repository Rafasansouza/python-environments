# Python Environments: `uv` vs `poetry` vs `venv+pip` (nativo)

Repositório rápido e objetivo para aprender **como configurar ambiente Python** usando:

1. **uv** (rápido e moderno)  
2. **Poetry** (gerenciamento completo de dependências e projetos)  
3. **Python nativo** com **venv + pip**  

---

## Estrutura sugerida do repositório

```
.
├── README.md
├── examples/
│   ├── uv/
│   │   ├── pyproject.toml
│   │   └── app.py
│   ├── poetry/
│   │   ├── pyproject.toml
│   │   └── app.py
│   └── native/
│       ├── requirements.txt
│       └── app.py
└── .gitignore
```

Cada pasta representa um mini‑projeto isolado para comparação.

---

## Comparativo rápido

| Critério | uv | Poetry | venv + pip |
|--------|----|--------|-----------|
| Foco | Velocidade | Projeto completo | Simplicidade |
| Arquivo base | pyproject.toml | pyproject.toml | requirements.txt |
| Lockfile | uv.lock | poetry.lock | pip freeze |
| Cria venv | Sim (.venv) | Sim | Sim |
| Rodar sem ativar venv | Sim | Sim | Não |
| Publicação PyPI | Básica | Completa | Manual |
| Curva de aprendizado | Baixa | Média | Baixa |

---

# 1) uv (rápido e moderno)

### Criar projeto
```bash
uv init
```

### Adicionar dependências
```bash
uv add requests
uv sync
```

### Executar
```bash
uv run python app.py
```

---

# 2) Poetry (padrão profissional)

### Criar projeto
```bash
poetry init -n
```

### Criar venv no projeto
```bash
poetry config virtualenvs.in-project true
```

### Usar apenas para dependências
```toml
[tool.poetry]
package-mode = false
```

### Instalar dependências
```bash
poetry install
poetry add requests
```

### Executar
```bash
poetry run python app.py
```

---

# 3) Python nativo (venv + pip)

### Criar ambiente virtual
```bash
python -m venv .venv
```

### Ativar ambiente
```bash
source .venv/Scripts/activate  # Windows Git Bash
```

### Instalar dependências
```bash
pip install -r requirements.txt
```

### Executar
```bash
python app.py
```

---

## Exemplo de app.py

```python
import requests

def main():
    r = requests.get("https://httpbin.org/get", timeout=10)
    print("status:", r.status_code)

if __name__ == "__main__":
    main()
```

---

## .gitignore recomendado

```gitignore
.venv/
__pycache__/
*.pyc
.vscode/
.idea/
dist/
build/
*.egg-info/
```

---

## Conclusão

- **Quer velocidade:** uv  
- **Quer padrão de time:** Poetry  
- **Quer o básico universal:** venv + pip  


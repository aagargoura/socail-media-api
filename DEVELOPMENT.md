# Development Standards & Best Practices

This document outlines the workflow, environment setup, and code quality standards required for contributing to the **social-media-api** project.

---

## 1. Environment & Workspace Setup

To maintain a consistent development environment across all contributors, adhere to the following setup rules:

* **Python Isolation**: Always use a local virtual environment (`.venv`) powered by Python 3.12+. Never install dependencies globally.
* **Automated Formatting**: Ensure your workspace uses the project's local `.vscode/settings.json` configurations so code auto-formats seamlessly on save.

---

## 2. Code Quality Automation (Ruff)

We use **Ruff** to instantly lint and format our Python codebase. This prevents structural bugs and keeps our FastAPI code highly readable by using our workspace settings.

### Manual Commands
While VS Code formats on save automatically, you can run Ruff manually from your terminal if needed:
```bash
# Check the entire project for linting errors
ruff check .

# Automatically fix all safe linting issues
ruff check . --fix

# Format all files according to style guidelines
ruff format .
```
---

## 3. FastAPI Project Hygiene

### Dependency Management
* **Production (`requirements.txt`)**: Contains strictly essential runtime packages (e.g., `fastapi`, `uvicorn`).
* **Development (`requirements-dev.txt`)**: Contains internal workflow tools only (e.g., `ruff`, `pytest`). Never let dev tools leak into production.

### Security & Secret Isolation
* **Zero Secret Leakage**: Database URLs, JWT secrets, and API tokens must reside exclusively in a local `.env` file.
* **Git Restrictions**: The `.env` file, `.venv/` directory, and `.ruff_cache/` folder are hard-blocked by `.gitignore` and must never be committed to Git.

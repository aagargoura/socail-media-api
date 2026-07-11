# Social Media API

A high-performance, asynchronous REST API built with Python 3.14 and FastAPI to power social media operations.

## Architecture & Folder Structure

```text
socail-media-api/
├── .venv/                  # Isolated Python 3.14 virtual environment
├── smapi/                  # Main source code directory
│   ├── models/             # Pydantic data schemas/models
│   │   └── post.py         # Post data shapes (UserPostIn, UserPost)
│   ├── __init__.py
│   └── main.py             # FastAPI application entry point
├── .gitignore              # Git ignore patterns for Python/macOS
├── DEVELOPMENT.md          # Internal developer standards guide
├── pyproject.toml          # Centralized Python tool configuration (Ruff)
├── README.md               # Main project overview documentation
├── requirements-dev.txt    # Development tools (Ruff linter & formatter)
└── requirements.txt        # Core application production dependencies
```

## Getting Started

### Prerequisites
* **macOS:** Apple Silicon (M1/M2/M3) or Intel
* **Python Version:** `3.14.x` (Managed via Homebrew / pyenv)
* **Package Manager:** `pip`

### Installation & Local Setup

1. **Clone the repository:**
   ```bash
   git clone git@github.com:aagargoura/socail-media-api.git
   cd socail-media-api
   ```

2. **Verify your local Python version environment:**
   ```bash
   python3 --version  # Should output 3.14.x
   ```

3. **Activate the virtual environment:**
   ```bash
   source .venv/bin/activate
   ```

4. **Install project dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

## Running the Application

To spin up the ASGI development server with hot-reloading active, run the Uvicorn command from the root directory:

```bash
uvicorn smapi.main:app --reload
```

* **API Endpoint:** [http://127.0.0.1:8000](http://127.0.0.1:8000)

## API Testing with Insomnia

This project uses **Insomnia**, a lightweight, fast, and privacy-focused desktop client, to build, test, and debug our HTTP API endpoints. 

### How to use Insomnia with this project:
1. **Download**: Install the desktop client from the [Official Insomnia Website](https://insomnia.rest).
2. **Import Collection**: Import the provided environment JSON file (if available in this repository) to load pre-configured endpoints.
3. **Set Environment**: Select your active environment (e.g., `Development` or `Production`) from the top-left dropdown.
4. **Send Requests**: Choose your target HTTP method (GET, POST, PUT, DELETE), configure any required request bodies or headers, and click **Send**.

## DevOps & CI/CD Considerations

* **Dependency Management:** Always freeze your project packages using `pip freeze > requirements.txt` before pushing shifts upstream.
* **Environment Variables:** Maintain localized secret profiles in an uncommitted `.env` file at the root layout.

## 🧹 Code Quality with Ruff

This project uses **Ruff** as its unified Python linter and code formatter to maintain a consistent style and automatically fix code issues.

### 1. Local Installation
The tool is tracked as a development dependency. To install it, make sure your virtual environment is active and run:
```bash
pip install -r requirements-dev.txt
```

### 2. VS Code Integration
To enable auto-formatting and automatic import sorting every time you save a file, ensure you have the official **Ruff** VS Code extension installed and add the following block to your `.vscode/settings.json`:

```json
{
    "[python]": {
        "editor.codeActionsOnSave": {
            "source.organizeImports": "explicit",
            "source.fixAll": "explicit"
        }
    },
    "editor.formatOnSave": true,
    "ruff.format.preview": true,
    "editor.defaultFormatter": "charliermarsh.ruff"
}
```
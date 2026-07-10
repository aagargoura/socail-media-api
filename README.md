# Social Media API

A high-performance, asynchronous REST API built with Python 3.14 and FastAPI to power social media operations.

## Architecture & Folder Structure

```text
socail-media-api/
├── .venv/               # Isolated Python 3.14 virtual environment
├── smapi/               # Main source code directory
│   ├── __init__.py
│   └── main.py          # FastAPI application entry point
├── .gitignore           # Git ignore patterns for Python/macOS
├── README.md            # Project documentation
└── requirements.txt     # Locked project dependencies
```

## Getting Started

### Prerequisites
* **macOS:** Apple Silicon (M1/M2/M3) or Intel
* **Python Version:** `3.14.x` (Managed via Homebrew / pyenv)
* **Package Manager:** `pip`

### Installation & Local Setup

1. **Clone the repository:**
   ```bash
   git clone <your-repository-url>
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
* **Interactive Open-API Docs (Swagger UI):** [http://127.0.0](http://127.0.0)
* **Alternative Interactive Docs (ReDoc):** [http://127.0.0](http://127.0.0)

## DevOps & CI/CD Considerations

* **Dependency Management:** Always freeze your project packages using `pip freeze > requirements.txt` before pushing shifts upstream.
* **Environment Variables:** Maintain localized secret profiles in an uncommitted `.env` file at the root layout.

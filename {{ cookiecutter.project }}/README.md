# {{ cookiecutter.project }}

{{ cookiecutter.description }}

***

# Development setup

Install development environment (creates `.venv` automatically):

```bash
uv sync --group dev
````

Add a runtime dependency:

```bash
uv add numpy
```

Add a development dependency:

```bash
uv add --group dev pytest
```

Run tests:

```bash
uv run pytest
```

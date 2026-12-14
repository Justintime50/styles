# Python

## Tools

- **Coverage:** [pytest-cov](https://github.com/pytest-dev/pytest-cov)
- **Dependency Management:** [uv](https://github.com/astral-sh/uv)
- **Docs:** [pdoc](https://github.com/mitmproxy/pdoc)
- **Linter/Formatter:** [Ruff](https://github.com/astral-sh/ruff)
  - Config file found in this repo: `pyproject.toml`
- **Security:** [Bandit](https://github.com/PyCQA/bandit)
- **Static Analysis:** [mypy](https://github.com/python/mypy)
- **Tests:** [pytest](https://github.com/pytest-dev/pytest)
- **VCR:** [VCR.py](https://github.com/kevin1024/vcrpy)

## Styles

- Threads can't be killed easily in Python. Keep that in mind when writing concurrent code
- Don't define raw paths. Prefer `pathlib` (eg: `Path(base) / "file.txt"`) over `os.path.join()`, since it builds paths for the current OS (eg: slashes on Windows)
- Use `datetime.timedelta` to offset a date so months and years roll over automatically. Don't add `+6` to a date or year, which errors on cases like a month with 35 days
- Mock an item where it is used, not where it came from
- Lint with `ruff check` and check formatting with `ruff format --check` on both the package and the tests, with import sorting (`extend-select = ["I"]`) on
- Declare dev tooling in a `dev` optional-dependency group in `pyproject.toml`, pinned to a major or minor (eg: `pytest == 8.*`), and install with `uv venv` plus `uv pip install -e '.[dev]'`
- Type hint the public API, ship a `py.typed` marker, and run mypy over the package and the tests
- Measure branch coverage (eg: `--cov-branch`)

Generally, don't check that a file exists before removing it. If the file is deleted between the check and the removal, it errors:

```python
# Anti-pattern
if os.path.isfile(file_path):
    os.remove(file_path)

# Use instead
try:
    os.remove(file_path)
except FileNotFoundError:
    pass
```

Unindent assertions from pytest context managers (eg: `pytest.raises`):

```python
# This will fail
with pytest.raises(Error) as error:
    my_function('BAD_INPUT')

    assert str(error.value) == 'You sent bad input'

# This will succeed
with pytest.raises(Error) as error:
    my_function('BAD_INPUT')

assert str(error.value) == 'You sent bad input'
```

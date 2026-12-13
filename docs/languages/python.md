# Python

## Tools

- **Dependency Management:** [uv](https://github.com/astral-sh/uv)
- **Linter/Formatter:** [Ruff](https://github.com/astral-sh/ruff)
  - Config file found in this repo: `pyproject.toml`
- **Security:** [Bandit](https://github.com/PyCQA/bandit)
- **Static Analysis:** [mypy](https://github.com/python/mypy)
- **Tests:** [pytest](https://github.com/pytest-dev/pytest)
- **VCR:** [VCR.py](https://github.com/kevin1024/vcrpy)

## Styles

- You can't kill threads easily in Python, keep this in mind when playing with concurrency
- Do not define raw paths. Prefer `pathlib` (eg: `Path(base) / "file.txt"`) over `os.path.join()`, as it builds the paths for you depending on what OS you're on (eg: slashes on Windows)
- Use `datetime.timedelta` to offset a date which will automatically roll over months and years as needed. Do not add `+6` to a date or year as you will run into an error such as a month not being able to contain 35 days
- "Mock an item where it is used, not where it came from."

It's generally an anti-pattern to do something like the following. If a file got deleted between the check and it being removed, it will error:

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

Ensure that error assertions are unindented from a pytest context helper (bites me all the time):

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

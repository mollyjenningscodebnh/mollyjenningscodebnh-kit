# mollyjenningscodebnh-kit

Count lines, words and characters, with totals.

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m mollyjenningscodebnh_kit.cli --help
```

```python
from mollyjenningscodebnh_kit.core import MollyjenningscodebnhTool

tool = MollyjenningscodebnhTool()
print(tool)
```

## Layout

```
mollyjenningscodebnh_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 mollyjenningscodebnh

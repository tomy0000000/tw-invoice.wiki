## Release workflow

1. Bump version in `__init__.py`
2. Manually dispatch test releases in GitHub Actions
3. Testing with [instructions below](#testing-release-on-testpypi)
4. Publish release on GitHub to trigger stable release

## Testing release on TestPyPI

1. Setup and activate a new virtual environment

```shell
python -m venv env
source env/bin/activate
```

2. Download the test release on TestPyPI

_Add `extra-index-url` so we can install other dependencies from standard PyPI_

```shell
--extra-index-url https://pypi.org/simple/
```

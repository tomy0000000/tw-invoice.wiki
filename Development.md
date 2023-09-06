## Release workflow

1. Bump version in `__init__.py`
2. Manually dispatch test releases in GitHub Actions
3. Testing with [instructions below](#testing-release-on-testpypi)
4. Publish the release on GitHub by pushing version tag to trigger a stable release

## Testing release on TestPyPI

1. Setup and activate a new virtual environment

```shell
python -m venv env
source env/bin/activate
```

2. Download the test release on TestPyPI

Only installing `tw_invoice`

```shell
pip install --upgrade tw_invoice --index-url 'https://test.pypi.org/simple/' --extra-index-url 'https://pypi.org/simple/
```

When installing from `requirements.txt` with other dependencies, add the `extra-index-url` parameters so that other dependencies cab be installed from standard PyPI

```shell
pip install -r requirements.txt --extra-index-url 'https://pypi.org/simple/'
```

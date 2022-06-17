## Testing release on TestPyPI

1. Setup and activate new virtual environment

```shell
python -m venv env
source env/bin/activate
```

2. Download test release on TestPyPI

_Add `extra-index-url` so we can install other dependencies from standard PyPI_

```shell
--extra-index-url https://pypi.org/simple/
```

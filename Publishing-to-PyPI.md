We use `flit` to publish ProofFrog to PyPI so it can be installed using pip.

1. Set up a `.pypirc` file containing an API token
    - https://pypi.org/help/#apitoken
    - https://packaging.python.org/en/latest/specifications/pypirc/
    - https://flit.pypa.io/en/stable/upload.html

2. Push to GitHub with a bumped version number in `pyproject.toml`

3. Run `flit publish` (https://flit.pypa.io/en/stable/)
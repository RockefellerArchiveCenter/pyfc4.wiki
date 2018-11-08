## Bumping version and Uploading to PYPI

  * Bump version in `setup.py`
  * rebuild distribution:
```
python setup.yp sdist
```
  * upload to [PYPI](https://pypi.org/project/pyfc4/):
```
python -m twine upload dist/*
```
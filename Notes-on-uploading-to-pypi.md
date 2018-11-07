## python packaging notes

### Ensure current working copy is the version/branch you want to upload:
* Check current git branch, tag
* With setuptools_scm and docker environment: `docker-compose run app python -c "from setuptools_scm import get_version; print(get_version())"`

ensure you have updated version in setup.py
```
pip install twine

python setup.py sdist bdist_wheel

# upload to test
twine upload --repository testpypi dist/*

# upload to pypi
twine upload dist/*
```
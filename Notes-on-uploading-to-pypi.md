## python packaging notes
Assumes use of docker-based build enviornment with twine/setuptools_scm installed.

### Ensure current working copy is the version/branch you want to upload:
* Check current git branch, tag
* With setuptools_scm and docker environment: 
```bash
docker-compose run app python -c "from setuptools_scm import get_version; print(get_version())"
```

### Build distribution
```bash

python setup.py sdist bdist_wheel

# upload to test
twine upload --repository testpypi dist/*
# or ... dist/alosi/x.x.x*

# upload to pypi
twine upload dist/*
```
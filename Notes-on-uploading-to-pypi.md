<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [python packaging notes](#python-packaging-notes)
  - [Ensure current working copy is the version/branch you want to upload:](#ensure-current-working-copy-is-the-versionbranch-you-want-to-upload)
  - [Build distribution](#build-distribution)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->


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
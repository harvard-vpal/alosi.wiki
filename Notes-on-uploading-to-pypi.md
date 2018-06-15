## python packaging notes

```
pip install twine

python setup.py sdist bdist_wheel

# upload to test
twine upload --repository testpypi dist/*

# upload to pypi
twine upload dist/*
```
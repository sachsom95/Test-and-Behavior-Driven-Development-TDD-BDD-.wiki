To run unit test we will call

```
python3 -m unittest
```

Run in Verbose mode to get more details
```
python3 -m unittest -v
```

We will here use both pytest and nose as framework for testing you can run nose using

```
nosetest -v
```
and pytest with 

```
pytest -v
```

we can add coverage to code base using 
```
python3.8 -m pip install coverage
```

Get coverage report using 

```
coverage report -m
```

We can have a `setup.cfg` like this for the test runners for better outputs

```
[nosetests]
verbosity=2
with-spec=1
spec-color=1
with-coverage=1
cover-erase=1
cover-package=triangle

[coverage:report]
show_missing = True

[tool:pytest]
addopts = -vv --tb=short --strict-markers --cov=triangle --cov-report=term-missing --cov-report=html --cov-branch
testpaths = .
python_files = test_*.py
python_classes = Test*
python_functions = test_*

```
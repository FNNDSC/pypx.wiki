Welcome to the pypx wiki!


### Release process notes

#### Check README.rst syntax
```
rstcheck README.rst
```

#### Publish to Pypi
```
$> python setup.py sdist
$> twine upload dist/pypx-0.3.tar.gz
```

#### Tag Github version
```
$> git tag 0.3
$> git push origin --tags
```
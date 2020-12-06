unit tests locally
===========

1. Turn on all cython checks in ``setup.py`` `compiler_directives`
1. run ``make distcheck``. If it fails for some `tar` error, try removing `dist/` that has old releases.
1. The examples are run and require `pypmc` to be installed for both python2 and python3

documentation
=============

1. synchronize `README.md` and `doc/abstract.txt`
1. go to `doc`, `make clean`, `make html` check for warnings, build errors

Check docs on github.io

1. all examples listed in the sphinx-build examples section?
1. if new functions were added, are they in the reference guide? User guide?
1. Do example outputs in doc look nice? Is the font not too large to cause overlap?
1. is the math properly rendered?
1. current year in `conf.py`

bump version
===========

Only if tests and docs are fine, go to `pypmc/_version.py`, update the version number and commit and push so the checks are run on travis and the docs are pushed to `github.io`. Wait 5 min, do a final check of the docs.

build source distribution
========

    python3 setup.py sdist

upload code manually
===========
**This is now done automatically from travis with a new github release tag**

Based on https://packaging.python.org/en/latest/distributing.html#uploading-your-project-to-pypi, do

1. Sign the tar ball `cd dist/ && gpg --detach-sign -a pypmc-1.1.tar.gz`
1. Make sure only the tarball and the `.asc` file are in `dist` directory, then `twine upload *`
1. If you run into `KeyError: "Missing 'pypmc' section from the configuration file"`, pay attention to this issue https://github.com/pypa/twine/issues/50 and create a `~/.pypirc` file that looks like this
```
[distutils]
index-servers = pypi

[pypi]
username: FredRos
password: ***
```

where `username` refer to a `pypi` account, see https://docs.python.org/2/distutils/packageindex.html#pypirc

github release
==============

add a new release, github automatically adds the tag, attach the tarball uploaded to pypi

zenodo
======

It automatically creates a new doi for a new release on github and the `Readme.md` automatically retrieves the latest badge. Cool!





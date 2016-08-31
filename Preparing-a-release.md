unit tests
===========

1. Turn on all cython checks in ``setup.py`` 
1. run ``make distcheck``. If it fails for some `tar` error, try removing `dist/`.

documentation
=============

1. synchronize `README.md` and `doc/abstract.txt`
1. go to `doc`, `make clean`, `make html` chedist/ck for warnings, builpypmc-1.1.tar.gz.ascd errors
1. all examples listed in the sphinx-build examples section?
1. if new functions were added, are they in the reference guide? User guide?
1. Do example outputs in doc look nice?
1. is the math properly rendered?
1. current year in `conf.py`

upload code
===========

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

upload html documentation
=========================

1. after building and inspecting the docs, go to `doc/_build/html` and zip all files `zip pypmc-1.1.zip *`. Make sure `index.html` is **not** in a subdirectory but at top level
1. login to https://pypi.python.org/pypi?%3Aaction=pkg_edit&name=pypmc
1. upload the zipped documentation, check that it renders fine. Links for hires png's in the examples section don't work.

github release
==============

add a new release, github automatically adds the tag, attach the tarball uploaded to pypi

zenodo
======

It automatically creates a new doi for a new release on github and the `Readme.md` automatically retrieves the latest badge. Cool!

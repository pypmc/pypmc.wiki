unit tests
===========

1. Turn on all cython checks in ``setup.py`` 
1. run ``make distcheck``

documentation
=============

1. synchronize `README.md` and `doc/abstract.txt`
1. go to `doc`, `make clean`, `make html` check for warnings, build errors
1. all examples listed in the sphinx-build examples section?
1. if new functions were added, are they in the reference guide? User guide?
1. Do example outputs in doc look nice?
1. is the math properly rendered?
1. current year in `conf.py`

upload
======

Follow https://packaging.python.org/en/latest/distributing.html#uploading-your-project-to-pypi using twine. Sign the tar ball. Make sure only the tarball and the `.asc` file are in `dist` before running `twine upload dist/*`

unit tests locally
===========

1. Turn on all cython checks in ``setup.py`` `compiler_directives`
1. run ``make distcheck``. If it fails for some `tar` error, try removing `dist/` that has old releases.
1. The examples are run and require `pypmc` to be installed for python3 only. We do not support python3 anymore.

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

Only if tests and docs are fine, go to `pypmc/_version.py`, update the version number and commit.
Tag the commit as ``vX.Y`` and push so the checks are run on Github actions, and the documentation is automatically built.

github release
==============

Choose the previously pushed tag and add a new release based on it. A tarball is autmatically created by Github.

build source distribution
========

**This is now automatically built and uploaded with ``twine`` as part of the Github Actions workflow, upon
a new tag being pushed to Github.**

To build it manually, run:

    python3 setup.py sdist

upload code manually
===========

**This is now automatically acheved as part of the Github Actions workflow, upon a new tag being pushed to Github.**

zenodo
======

**This is now automatically acheved as part of the Github Actions workflow, upon a new release being created on Github.**

It automatically creates a new doi for a new release on github and the `Readme.md` automatically retrieves the latest badge. Cool!


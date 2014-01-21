## code coverage
Install the `coverage` package (`python-coverage` in ubuntu). Then do
``nosetests --with-coverage --cover-package=pypmc --cover-html --cover-html-dir /tmp/cover ...``
and point your webbrowser to `/tmp/cover/index.html`. Click on a file name to see exactly which lines of the pypmc code have not been run in the tests.


## Running tests for python 3
install `python3` and all dependencies (explicitly for python3)
install `nosetests3` (nose test runner for python3)

run tests as for python 2 but use command `nosetests3`
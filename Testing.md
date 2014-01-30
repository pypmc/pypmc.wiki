## code coverage
Install the `coverage` package (`python-coverage` in ubuntu). Then do
```sh
nosetests --with-coverage --cover-package=pypmc --cover-html --cover-html-dir /tmp/cover ...
```
and point your webbrowser to `/tmp/cover/index.html`. Click on a file name to see exactly which lines of the pypmc code have not been run in the tests. Note that `coverage` doesn't seem to work with running tests in parallel unfortunately. In case of an error about ``File exists``, prepend `rm -r /tmp/cover; ` to the nosetests command or append `--cover-erase` as additional option.

## test attributes
Often you just want to run the fast tests. See https://nose.readthedocs.org/en/latest/plugins/attrib.html how to attach an attribute `slow` to a test and to ignore it with nosetests. Note that it is not counted as a skipped test, though.

## Running tests for python 3
install `python3` and all dependencies (explicitly for python3)
install `nosetests3` (nose test runner for python3)

run tests as for python 2 but use command `nosetests3`
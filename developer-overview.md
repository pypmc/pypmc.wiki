## Adding a subpackage
Create a subdirectory in the tree `pypmc/pypmc/foo`. Create `__init__.py`, add a short docstring and import the modules that you want exposed to the user

```python
'''short description

'''

from . import baz
```

## Adding a module
Every new module should come along with unit tests, for module `foo.py` create `foo_test.py` and create tests in there; e.g., implement
```python
class TestFoo(unittest.TestCase):
...
```
and run the tests using `nosetests`. Remember to create unit tests, so the tests should only test `foo`  and avoid implicit tests of other modules as much as possible.

Add the module to the package imports in `__init__.py`.

### Documentation
When adding a new module `foo`, remember to add a new page by creating a file `doc/foo.rst`

```rst

foo
===

.. automodule:: foo
```
 and adding an entry in the table of contents in `doc/index.rst` such as

```rst
Contents:

.. toctree::
   :maxdepth: 2

   foo
```

## Running tests for python 3
install `python3` and all dependencies (explicitly for python3)
install `nosetests3` (nose test runner for python3)

run tests as for python 2 but use command `nosetests3`
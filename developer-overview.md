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
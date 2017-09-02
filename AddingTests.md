## How to add new tests

* Add a new file somewhere in a subdirectory of `tests/`.
* Make sure your new file's name matches `test_*.py`, else it won't be run.
* If you add a new subdirectory in `tests/`, make sure it contains an `__init__.py`. Else you won't be able to import modules from `src/`.
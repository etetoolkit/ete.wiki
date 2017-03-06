Contributing to ETE
===================

BUG reports, Feature Request and General discussion
---------------------------------------------------------

The preferred way to report a problem or request/discuss new features is by
opening a new issue at http://github.com/jhcepas/ete/issues. 
(Please, make sure there is no other issues pointing to the same topic)


Pull Requests (either code or documentation)
--------------------------------------------

Contributions to the main code, unit-tests and documentation are very
welcome. The preferred procedure is: 

1. Clone the master branch
2. Add features or correct bugs as necessary (keep your branch in sync with the upstream master branch)
2.1 For new features, add doc string documentation and unitests functions where necessary.
2.2 For new modules, add documentation, unittests and a tutorial section. 
3. Send a Pull Request for code review and discussion


Running tests (development version)
-----------------------------------

In order to run the tests, first clone ete::

    git clone https://github.com/jhcepas/ete

then while having a ``virtualenv`` active or while using some other python container run::

    pip install -e ete/

If this finished without errors you can install the necessary tools using::

    ete3 build install_tools

And again if everything finished without errors, tests can finally be executed with::

    python -m ete3.test.test_all


Coverage report
---------------

In addition to the test execution above, if you wish to calculate test coverage, first install ``coverage``::

    pip install coverage

and then run::

    coverage run -m ete3.test.test_all

If in addition you want a pretty html report of test coverage run::

    coverage html

and use a web-browser to open ``htmlcov/index.html``.
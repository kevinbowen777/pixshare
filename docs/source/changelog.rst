.. _`changelog`:

=========
Changelog
=========

``pixshare`` issues are filed on `GitHub <https://github.com/kevinbowen777/pixshare/issues>`_, and each ticket number here corresponds to a closed GitHub issue.

All notable changes to this project will be documented in this file.

The format is based on `Keep a Changelog <https://keepachangelog.com/en/1.0.0/>`_, and this project adheres to `Semantic Versioning <https://semver.org/spec/v2.0.0.html>`_.

This project uses `towncrier <https://towncrier.readthedocs.io/>`_ for keeping
the changelog. DO NOT commit any changes to this file.

Backward incompatible (breaking) changes should only be introduced in major versions
with advance notice in the **Deprecations** section of releases.


..
    You should *NOT* be adding new change log entries to this file, this
    file is managed by towncrier. You *may* edit previous change logs to
    fix problems like typo corrections or such.
    To add a new change log entry, please see
    https://pip.pypa.io/en/latest/development/contributing/#news-entries
    but note that in toolbox the "news/" directory is named "changelog/".

.. towncrier release notes start

pixshare 0.2.11 (2026-12-13)
============================

New features
------------

-  (`#362 <https://github.com/kevinbowen777/pixshare/362>`_): Upgrade Django to 6.1.4

-  (`#362 <https://github.com/kevinbowen777/pixshare/362>`_): Add support for Python 3.15


Security updated
----------------

-  (`#359 <https://github.com/kevinbowen777/pixshare/359>`_): Rewrite GitHub actions with zizmor remediation


Contributor-facing changes
--------------------------

-  (`#358 <https://github.com/kevinbowen777/pixshare/358>`_): Upgrade BitBucket remote repo URL

pixshare 0.2.10 (2026-11-13)
============================

Security updated
----------------

-  (`#357 <https://github.com/kevinbowen777/pixshare/357>`_): Update pip to 26.3

-  (`#357 <https://github.com/kevinbowen777/pixshare/357>`_): Update psycopg to 3.3.9

-  (`#357 <https://github.com/kevinbowen777/pixshare/357>`_): Update Django to 6.1.3


Contributor-facing changes
--------------------------

-  (`#357 <https://github.com/kevinbowen777/pixshare/357>`_): Update djlint to 1.50.0

-  (`#357 <https://github.com/kevinbowen777/pixshare/357>`_): Update coverage to 7.17.2

-  (`#357 <https://github.com/kevinbowen777/pixshare/357>`_): Update myst-parser to 5.2.0

pixshare 0.2.9 (2026-11-01)
===========================

Security updated
----------------

-  (`#355 <https://github.com/kevinbowen777/pixshare/355>`_): Update .python-version with 3.14.10, 3.13.18, 3.12.16

-  (`#355 <https://github.com/kevinbowen777/pixshare/355>`_): Update certifi to 2026.10.23

-  (`#355 <https://github.com/kevinbowen777/pixshare/355>`_): Update pip to 26.2.2

-  (`#355 <https://github.com/kevinbowen777/pixshare/355>`_): Update pillow to 13.0.0


Improved documentation
----------------------

-  (`#355 <https://github.com/kevinbowen777/pixshare/355>`_): Remove legacy license classifier


Contributor-facing changes
--------------------------

-  (`#355 <https://github.com/kevinbowen777/pixshare/355>`_): Update ruff rules & fix reported errors

-  (`#355 <https://github.com/kevinbowen777/pixshare/355>`_): Update nox to 2026.10.20

-  (`#355 <https://github.com/kevinbowen777/pixshare/355>`_): Update djlint to 1.49.0

pixshare 0.2.8 (2026-10-15)
===========================

Security updated
----------------

-  (`#353 <https://github.com/kevinbowen777/pixshare/353>`_): Update Django to 6.1.2


Contributor-facing changes
--------------------------

-  (`#352 <https://github.com/kevinbowen777/pixshare/352>`_): Update testing for Python 3.14.8, 3.13.16, 3.12.15

-  (`#352 <https://github.com/kevinbowen777/pixshare/352>`_): Update djlint to 1.46.4

pixshare 0.2.7 (2026-09-30)
===========================

Improved documentation
----------------------

-  (`#300 <https://github.com/kevinbowen777/pixshare/300>`_): Link CHANGELOG to Sphinx documentation

-  (`#300 <https://github.com/kevinbowen777/pixshare/300>`_): Restructure documentation

-  (`#300 <https://github.com/kevinbowen777/pixshare/300>`_): Add CONTRIBUTING document

-  (`#300 <https://github.com/kevinbowen777/pixshare/300>`_): Add myst-parser dependency


Contributor-facing changes
--------------------------

-  (`#300 <https://github.com/kevinbowen777/pixshare/300>`_): Update djlint to 1.46.2

-  (`#300 <https://github.com/kevinbowen777/pixshare/300>`_): Update werkzeug to 3.1.9

-  (`#300 <https://github.com/kevinbowen777/pixshare/300>`_): Update psycopg to 3.3.6

-  (`#350 <https://github.com/kevinbowen777/pixshare/350>`_): Fix Coverage context warnings

pixshare 0.2.6 (2026-09-09)
===========================

Contributor-facing changes
--------------------------

-  (`#338 <https://github.com/kevinbowen777/pixshare/338>`_): Initial zizmor remediation. Pin GitHub actions to hashes.

-  (`#341 <https://github.com/kevinbowen777/pixshare/341>`_): Update nox to 2026.8.17

-  (`#341 <https://github.com/kevinbowen777/pixshare/341>`_): Update django-debug-toolbar to 7.1.1

-  (`#341 <https://github.com/kevinbowen777/pixshare/341>`_): Update testing to Python 3.14.7, 3.13.15, and 3.12.14

-  (`#346 <https://github.com/kevinbowen777/pixshare/346>`_): Update djlint to 1.46.1

-  (`#346 <https://github.com/kevinbowen777/pixshare/346>`_): Update django-debug-toolbar to 8.0.0

-  (`#346 <https://github.com/kevinbowen777/pixshare/346>`_): Update psycopg to 3.3.5

-  (`#346 <https://github.com/kevinbowen777/pixshare/346>`_): Update towncrier to 26.9.0

-  (`#346 <https://github.com/kevinbowen777/pixshare/346>`_): Upgrade environs to 15.2.0

-  (`#347 <https://github.com/kevinbowen777/pixshare/347>`_): Replace master with main in static gh action

-  (`#348 <https://github.com/kevinbowen777/pixshare/348>`_): Upgrade GitHub actions to latest versions


New features
------------

-  (`#346 <https://github.com/kevinbowen777/pixshare/346>`_): Upgrade Django to 6.1.1

pixshare 0.2.5 (2026-08-20)
===========================

Improved documentation
----------------------

-  (`#619 <https://github.com/kevinbowen777/pixshare/619>`_): Add towncrier 25.8.0.


New features
------------

-  (`#642 <https://github.com/kevinbowen777/pixshare/642>`_): Upgrade to Django 6.0.8

pixshare 0.2.4 (2026-07-31)
===========================

Contributor-facing changes
--------------------------

- : Add Python 3.14 support.

-  (`#333 <https://github.com/kevinbowen777/pixshare/333>`_): Update with Python 3.14.6 & 3.13.14.

-  (`#335 <https://github.com/kevinbowen777/pixshare/335>`_): Rename default branch to main.


Deprecations (removal in next major release)
--------------------------------------------

-  (`#329 <https://github.com/kevinbowen777/pixshare/329>`_): Drop support for Python 3.11.


New features
------------

-  (`#299 <https://github.com/kevinbowen777/pixshare/299>`_): Upgrade Django to 6.0.7.

pixshare 0.2.3 (2025-04-25)
===========================

Contributor-facing changes
--------------------------

-  (`#247 <https://github.com/kevinbowen777/pixshare/247>`_): Update Poetry to 2.1.2.


Deprecations (removal in next major release)
--------------------------------------------

-  (`#243 <https://github.com/kevinbowen777/pixshare/243>`_): Drop Python 3.10 support.


Improved documentation
----------------------

-  (`#242 <https://github.com/kevinbowen777/pixshare/242>`_): Update Sphinx to 8.2.3.


New features
------------

-  (`#248 <https://github.com/kevinbowen777/pixshare/248>`_): Upgrade Django to 5.2.


Security updated
----------------

-  (`#251 <https://github.com/kevinbowen777/pixshare/251>`_): Replace safety package with pip-audit.

pixshare 0.2.2 (2025-01-20)
===========================

Contributor-facing changes
--------------------------

-  (`#188 <https://github.com/kevinbowen777/pixshare/188>`_): Add support for Python 3.13

-  (`#227 <https://github.com/kevinbowen777/pixshare/227>`_): Re-build pyproject for Poetry 2.0.


New features
------------

-  (`#219 <https://github.com/kevinbowen777/pixshare/219>`_): Upgrade Django to 5.1.4

pixshare 0.2.0 (2023-12-30)
===========================

Contributor-facing changes
--------------------------

-  (`#106 <https://github.com/kevinbowen777/pixshare/106>`_): Update Python to 3.12.1.

-  (`#97 <https://github.com/kevinbowen777/pixshare/97>`_): Upgrade Poetry to 1.7.1.


Deprecations (removal in next major release)
--------------------------------------------

-  (`#94 <https://github.com/kevinbowen777/pixshare/94>`_): Drop support for Python 3.9.


Improved documentation
----------------------

- : Update Sphinx theme to Furo


New features
------------

-  (`#103 <https://github.com/kevinbowen777/pixshare/103>`_): Upgrade to Django 5.0.

pixshare 0.0.1 (2023-06-20)
===========================

Contributor-facing changes
--------------------------

- : Add support for Python 3.11


New features
------------

- : Support Django 4.2.2


Miscellaneous internal changes
------------------------------

- : Initial commit

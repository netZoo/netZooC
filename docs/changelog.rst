==========
Changelog
==========

0.3.2 (2026-12-18)
------------------

- Fixed PUMA crashing on macOS and Linux. PUMA's regulator limits
  (``MAXTFS`` and ``MAXMIRS``) go from 1500 down to 1000, matching PANDA, so
  PUMA now accepts at most 1000 regulators.
- PANDA and PUMA are compiled with ``gcc`` and linked with ``-lm`` instead of
  ``g++``, since both are plain C. Compiling PUMA with ``g++`` could also make
  it crash on Linux.
- PUMA's usage message (``./PUMA`` with no arguments) now lists the ``-u``
  option, the file with the list of miRNAs.
- Continuous integration moved from Travis CI to GitHub Actions. It builds and
  tests PANDA and PUMA on Ubuntu and macOS. The Travis configuration is
  removed.
- Rewrote the PANDA and PUMA regression tests and added a reference PUMA
  network.
- The documentation builds on Read the Docs again, and the installation guide
  is updated.

0.3.1 (2025-06-09)
------------------

- README: Zenodo DOI badge and a clearer quick-start guide.

0.3 (2023-02-13)
----------------

- Added PUMA (PANDA Using MicroRNA Associations), the C implementation by
  Marieke Kuijjer, with tests.
- Added this documentation site. The user guide moved here from
  ``UserGuide.md``.
- Renamed the source directory from ``netzoo-c`` to ``netZooC``.

0.2 (2019-05-31)
----------------

- Added a Makefile and a header file for PANDA.
- Added a PANDA regression test on the toy dataset, run on Travis CI with code
  coverage.
- Added a user guide, ``UserGuide.md``.

0.1 (2019-05-29)
----------------

- First release: PANDA, the C implementation by Kimberly Glass.

Changelog
=========

2.1.1 - Unreleased
------------------

- Drop support for Python 3.7, because the available required packages have different behavior.
  [fschulze]

- Drop last use of ``pkg_resources``.
  [fschulze]

- Fix #14: correct version filtering for packages with un-normalized names.
  [cu-mnapier]

- Always yield a result for all elements to adapt to strict checking in devpi-server 7.x.
  [fschulze]


2.1.0 - 2026-05-08
------------------

- With devpi-server 7.0.0 filtering when inheriting from a constrained index works as expected.
  [fschulze]

- Fix version filtering with "*" (all) constraint.
  [fschulze]

- Rudimentary support for legacy (non PEP440) versions.
  [fschulze]

- Require devpi-server >= 6.10.0.
  [fschulze]

- Add support for Python 3.12, 3.13 and 3.14.
  [fschulze]

- Fix devpi import/export
  [amoutaux (Aurélien Moutaux)]


2.0.1 - 2023-03-18
------------------

- Fix filtering of simple links page.
  [EvaSDK (Gilles Dartiguelongue)]


2.0.0 - 2023-02-21
------------------

- Remove support for Python <= 3.6.
  [fschulze]

- Add testing for Python 3.8, 3.9, 3.10, 3.11 and PyPy-3.7.
  [fschulze]

- Require devpi-server >= 6.2.0.
  [fschulze]


1.0.0 - 2019-08-05
------------------

- Initial release.
  [fschulze (Florian Schulze)]

# SSCCE - MySTMD fails to build hidden pages

Tested with MyST versions:

* v1.6.0 - reproduces
* v1.5.1 - reproduces
* v1.5.0 - reproduces
* v1.4.0 - does not reproduce
* v1.3.28 - does not reproduce


## Expectation

The build output includes all 3 pages defined in the TOC:

* `index.html` (`index.md` - not hidden)
* `foo/index.html` (`foo.md` - hidden) 
* `foo/bar/index.html` (`foo/bar/index.md` - hidden)


## Actual behavior

Only `index.html` is rendered. All hidden pages are not included in the build output.

They _are_ included in the preview server when running `myst start`, but that doesn't
help me deploy my site :grin:


## Reproduction steps

* `pixi run render` (runs `myst build --html --strict`)
* Look in `_build/html`.
* `baz.html` should exist, or `baz/index.html` if using MyST 1.6.0.
* `foo/bar/index.html` should exist.

# dracor (development version)

* Fix `draco_decode()` example that failed when run with `--run-donttest`.
* `draco_decode()` now gives an informative error when a file cannot be read.
* Fix `draco_decode()` for URLs on Windows by downloading in binary mode.
* Force native routines to be called via registered symbols (fixes R-devel check
  NOTE).

# dracor 0.2.7

* Update the remote Draco test-data URL to use GitHub's raw file endpoint.

# dracor 0.2.6

* fix C++ 17 warning due to deprecation of std::iterator
  (reported by BDR)

# dracor 0.2.5

* fix gcc warning on gcc12 due to loop variable copying in draco library
  (reported by BDR)

# dracor 0.2.4

* fix compilation on gcc11 due to missing #include in draco library
  (reported by Uwe Ligges when 0.2.3 was submitted)

# dracor 0.2.3

* fix compilation on gcc11 due to missing #include in draco library (#3)
  (reported by BDR)
* fix for README URL
* dev: travis fixes

# dracor 0.2.2

* remove excess Draco library source code files (#1)
* fix build error on windows-oldrel due to gcc 4.9.3 compile error (#2)

# dracor 0.2.1

* `draco_decode()` can now decode a URL or file on disk
* Add `Enhances: rgl` so that we can use rgl in examples
* Better error messages

# dracor 0.2

* First released version
* Passes local `R CMD check` without notes
* default return object is `rgl::mesh3d` (but package does not depend on rgl)
* now includes basic README

# dracor 0.1

* Added a `NEWS.md` file to track changes to the package.

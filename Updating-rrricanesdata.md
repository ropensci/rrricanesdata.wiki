In `rrricanesdata` project:

1. Run <u>./data-raw/update.R</u>
 + Commit changes to GitHub
2. Rebuild package with `devtools::build()`

In `drat` repository:

1. Run `drat::insertPackage([pkg_path], ".")` where `pkg_path` is file path to package tarball
2. Commit drat changes


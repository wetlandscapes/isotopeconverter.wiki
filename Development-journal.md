# 2019-05-24

Reviewed a lot of documentation from the [r-quantities](https://github.com/r-quantities) and related projects: `units`, `errors`, `quantities`, and `constants`. Seems like I might be able build some functionality on top of these packages. 

# 2019-05-25

Currently reviewing [R Packages](http://r-pkgs.had.co.nz/) and came across the `.onLoad` idea in the [Code chapter](http://r-pkgs.had.co.nz/r.html), which can be used to perform some "setup" functions when a package is loaded. This might be a good way to deal with adding custom isotope units to the `units` package. `.onLoad` is conventionally stored in a file called zzz.R in the R/ folder. Seems like I'm going to need to read _R Packages_ at least twice -- once while getting started and again when trying to figure out what I missed.

## Package metadata (`DESCRIPTION file`)

The [Package metadata](http://r-pkgs.had.co.nz/description.html) chapter in _R Packages_ provides a basic outline of what is contained in a DESCRIPTION file. For an example description file: https://github.com/r-quantities/units/blob/master/DESCRIPTION.

## Useful `devtools` functions

* `create`: Creates a package. This may not be necessary if using RStudio.
* `use_package`: Adds package dependencies and suggests to the description file.
* `load_all`: Loads all package dependencies.

## Other issues of interest

* Full list of author roles: http://www.loc.gov/marc/relators/relaterm.html
   * Common roles: cre, aut, and ctb

R packages need, at a minimum, a description file. I think this may get generated when you create a package in RStudio.

----

Idea: For the table of isotope standards, include three different formats:

1) R readable (as in when using the `View` function)
2) Formatted to be used in an html output from `kableExtra` and `knitr`
3) Formatted to be used in a latex output from `kableExtra` and `knitr`

## R package development resources

* [Developing Packages with RStudio](https://support.rstudio.com/hc/en-us/articles/200486488-Developing-Packages-with-RStudio)
* [R Package Development](https://www.youtube.com/playlist?list=PLk3B5c8iCV-T4LM0mwEyWIunIunLyEjqM) -- John Muschelli
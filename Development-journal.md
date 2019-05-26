# 2019-05-24

Reviewed a lot of documentation from the [r-quantities](https://github.com/r-quantities) and related projects: `units`, `errors`, `quantities`, and `constants`. Seems like I might be able build some functionality on top of these packages. 

# 2019-05-25

Currently reviewing [R Packages](http://r-pkgs.had.co.nz/) and came across the `.onLoad` idea in the [Code chapter](http://r-pkgs.had.co.nz/r.html), which can be used to perform some "setup" functions when a package is loaded. This might be a good way to deal with adding custom isotope units to the `units` package. `.onLoad` is conventionally stored in a file called zzz.R in the R/ folder. Seems like I'm going to need to read _R Packages_ at least twice -- once while getting started and again when trying to figure out what I missed.

## Package metadata (`DESCRIPTION`)

The [Package metadata](http://r-pkgs.had.co.nz/description.html) chapter in _R Packages_ provides a basic outline of what is contained in a DESCRIPTION file. For an example description file: https://github.com/r-quantities/units/blob/master/DESCRIPTION.

## Useful `devtools` functions

* `create`: Creates a package. This may not be necessary if using RStudio.
* `use_package`: Adds package dependencies and suggests to the description file.
* `load_all`: Loads all package dependencies.
* `document`: Converts Roxygen comments to a .Rd file for documentation (via `roxygen2::roxygenise`)
   * Seems like this would be better than completely re-building a package.
   * Downside is that links between documentation do not work unless the package is completely rebuilt.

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

# 2019-05-26

## Object documentation (`man/`)

This chapter largely focuses on using the `roxygen2` package for developing documentation, as it automates a number of elements associated with making the documentation, and mingles the documents and functions together. For more on `roxygen2`:

* https://cran.r-project.org/web/packages/roxygen2/index.html
* https://github.com/klutometis/roxygen

Objects covered by this chapter:

* Functions
* Packages
   * Requires some special formatting compared to functions.
* Classes, generics, methods
   * This includes S3, S4, and reference classes.

Anatomy of help file (parts in parentheses are optional):

* Name
* (Alias)
* Title
   * First line of a `roxygen2` skeleton
* Description
   * Second line of a `roxygen2` skeleton
* Usage
* Arguments (parameters)
* Details
   * Third+ lines of a `roxygen2` skeleton, before additional tags are included
* Value
* (Character strings)
* (Expressions)
* (Note)
* (Author(S))
* (S4 methods)
* (References)
* (See Also)
* Return
* Examples

### `roxygen2` comments of interest

Vocabulary:

* Blocks: Partition a function into different parts.
* Tags: Used to delineate blocks of information related to a function.
   * Use `@@` for a literal `@` sign.
* Formatting commands: Used to format help text, make references, etc. 

Example tags

* `@param <argument> <description of argument>`: Indicates that the `<argument>` is a parameter of the function.
   * Description should include the parameter type (e.g., numeric, string, factor).
   * Can combine parameters into a single description. Ex. `@param x, y Numeric vectors.`.
* `@examples`: Examples of how to use the function (like a miniature vignette).
   * Provides executable R code that will run when called from the `utils::example()` function. Ex. `example("sum")`
   * See `\dontrun{}` formats for not running some examples (because they were included to illustrate examples of failure).
* `@return <description>`: The output of the function. 
* `@seealso`: Good for pointing users to other commands, packages, or resources of interest related to a function.
* `@family`: Similar to `@seealso`, but used to reference a "family" of functions that are related.
* `@aliases`: Alternative function names -- makes it easier to find a function.
* `@keywords`: Keywords related to function.
   * Often used in the context of `@keywords internal` to highlight it is an "internal" function in the package, not really meant to be shared with regular users, but still of interest to the package developer and others that might be interested in extending the package (thus it still has documentation).
* `@docType`: Particularly useful when documenting a package. Ex. `@docType package`.
* `@slot`: Used to document the slot of an S4 class.
* `@rdname`: Associated with S4 method documentation.
* `@describeIn`: Also associated with S4 method documentation.
* `@include`: Used to specify the order in which S4 classes are created. Sets the `Collate` field in the `DESCRIPTION` file.

Example formatting

* `\code{}`: Similar to adding \`\` in markdown.
* `\link{}`: Use to link to a function in current or other package.
   * Ex. `\code{\link{<functioname>}}`
   * Ex. `\code{\link[<packagename>]{<functioname>}}`
* `\dontrun{}`: Used with the `@examples` tag. Can be expressed over multiple lines. Ex. `\dontrun{sum("a")}`. 

### Documenting classes, generics, and methods

#### S3

_Generics_

Documented as regular functions.

_Classes_

The constructor function is what gets documented, since there are no formal definitions.

_Methods_

These are the "." functions associated with generics like `print`. It's choose your own adventure for which of these get documented, though I'd err on providing too much information, rather than too little.

#### S4

_Generics_

Defined like a function.

_Classes_

Need to use a combination of `@slot` and `setClass()`. Ex:

```
#' An S4 class to represent a bank account.
#'
#' @slot balance A length-one numeric vector
Account <- setClass("Account",
  slots = list(balance = "numeric")
)
```

_Methods_

Must be documented. Is associated with either the class document, generic document, or its own document, depending on the complexity. 

#### Reference classes



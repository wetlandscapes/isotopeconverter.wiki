# Primary functionality

The intent of this package is pretty simple: Convert between different stable isotope units. In this context, some basic information would be useful for a minimal conversion:

1. Isotopic data.
2. The isotope associated with the data.
3. The unit "space" associated with the data (e.g., ratio, delta decimal).
4. The the resultant isotopic unit.

For example, if I wanted to convert a value of -80 (__data__) hydrogen-2 (__isotope__) (permil; __current unit__) to the equivalent ratio value in VSMOW2 (__resultant unit__).

## Strategies

There are a number of strategies I could pursue to accomplish the above outcome.

### Strategy: Mixture of functional and object oriented programming

In this context, I would use the `quantities` ecosystem of packages to do the conversions, but then output a "bare" list or dataframe (output type could be an argument) of values that were stripped of the superfluous information associated with `quantities`. I could, however, include a vignette of how to use the output with the `quantities` package.

### Strategy: Object oriented

#### S3 class

Create an S3 class that inherits a lot of the methods from `quantities`. In this context I would have a function that creates an `isotopes` class, which would be a vector with the following information:

* Data value
* Error
* Unit

__Define stable isotope-specific units__

Here I could define some basic units for the different conversions (e.g., delta decimal in SLAP vs pure ratios). In the context of the `units` package, I would likely have to build a table that highlights how the units in the package relate to how they are normally expressed. Those conversions could be expressed in a couple of different ways, depending on the output: For viewing in R itself, for export to an html file, and for export the a pdf via LaTeX. This would help explain some of the weirdness associated with the units, considering the limitations of the `units` and `udunits2` packages.

__Pros of approach__

* This would likely integrate better with the rest of the isotope ecosystem. For example, with known units, I'd never have to worry about someone passing non-sensical inputs.

__Cons of approach__

* This will likely take me longer to figure out.
* I'd have to build my architecture around another package that may change a lot in the future.

### Strategy: Functional

This would be the simplest form. It would literally just take in the information in the primary functionality section and spit out the converted units. I could potentially still incorporate error via the `errors` package. To keep things as simple as possible I would not share methods for defining units. The output would be a dataframe with two columns:

* Data
* Uncertainty

This version would not rely on any of the `quantities` packages. However, I could generate a vignette that illustrates how the output could work in the context of the `quantities` ecosystem. I can of like that idea.

# Other functionalities

## Error and error propagation

I'd like to be able to include and track error propagation associated with conversions.

## Units associated with data

Unit conversions being considered:

* delta (permil)
* delta (decimal)
* ratio (e.g., VSMOW2)
* fractional abundance
   * Simplifying assumptions:
      * Stable isotopes dominate.
      * If more than 2 stable isotopes, the least common is effectively 0. Make this assumption the default, but changeable.
      * How to handle more then 2 stable isotopes? List of number of stable isotopes for each element: https://en.wikipedia.org/wiki/List_of_elements_by_stability_of_isotopes. Looks like 10 is the max (tin).
         * I could assume that values are ordered by the number of neutrons.

## Table of isotopic standards

This list seems pretty comprehensive for both light and heavy isotopes: https://en.wikipedia.org/wiki/Reference_materials_for_stable_isotope_analysis

## Many different isotope conversions

Start by focusing on H and O. Then add C and N. After that I can add the other isotopes (e.g., S, Li).





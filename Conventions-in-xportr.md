_xportr_ strives to follow the guidance laid out in the [R Pacakges](https://r-pkgs.org/) manual.

We do deviate in the following ways:
  * We try and avoid the use of `::` in our code and use a [xportr-package.R](https://github.com/atorus-research/xportr/blob/devel/R/xportr-package.R) file to load all the needed imports.


#### Assertions

All public functions should check their arguments using the `{checkmate}` package. Please use snake case functions _(`assert_integer` instead of `assertInteger`)_.

```r
new_public_function <- function(a_string) {
  assert_string(a_string, min.chars = 1L)
  # ...
}
```
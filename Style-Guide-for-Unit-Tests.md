# Use of `::` in code

  * Avoid using `::` unless you need a function not available in https://github.com/atorus-research/xportr/blob/main/R/xportr-package.R
  * `withr::` is acceptable

# Test Styling

All tests should start with the `function_name`, colon and then a short but illuminating subject.  

For example,
  * test_that("xportr_fcn_name: Succinct but well-thought out test subject", {

# Use of test data

  * Use the Minimal tests function/data in the `.R` folder


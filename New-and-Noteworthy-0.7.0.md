Here's a list of the most noteworthy things in the 0.7.0 release which will be available for download on ?. You can see [issues for 0.7.0](https://github.com/angelozerr/tern.java/issues?milestone=5&page=1&state=closed)

# Performance improvment

## Validation

 * don't loop for file to validate if web resources file exists : use getFile(/script/@src).exists().
 * partial validator and not total.
Here's a list of the most noteworthy things in the 0.7.0 release which is available for download since 12/02/2014. You can see [issues for 0.7.0](https://github.com/angelozerr/eclipse-wtp-webresources/milestones/0.7.0)

# Performance improvment

See [issue 120](https://github.com/angelozerr/eclipse-wtp-webresources/issues/20)

## Validation

 * don't loop for file to validate if web resources file exists : use getFile(/script/@src).exists().
 * partial validator and not total.
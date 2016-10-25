The output includes a comment field. Possible values and their meanings:

* **bfgs-fail**: the bfgs optimiser did not converge, slower Newton-Raphson iterations were used instead
* **nr-fail**: the backup Newton-Raphson optimiser did not converge after 1000 iterations, Firth regression was used instead
* **firth-fail**: Firth regression failed - the adjusted p-value is therefore meaningless
* **large-se**: the standard error of the slope was greater than 3, suggesting separable or nearly separable data which does not model well with logistic regression. Firth regression was used instead, but may be a conservative estimate of the adjusted p-value
* **bad-chisq**: the contingency table has at least one entry which is zero or one, or multiple values of five or less, indicating problems with regression are likely to occur (and the chi-squared test assumptions are violated). Firth regression will be used as above
* **inv-fail**: the matrix inversion failed, including the pseudo-inverse, as the orthogonal decomposition by lapack wasn't possible. p-value will be set to 0, and should be investigated further. This should be very rare, if not something is wrong
* **zero-ll**: either the null (without k-mer presence) or full model could not be fitted, resulting in a likelihood of zero. The likelihood ratio test could therefore not be performed
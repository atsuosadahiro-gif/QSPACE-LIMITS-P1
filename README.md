# Six candidate families for cubic drift cancellation under timing uncertainty

Atsuo Sadahiro · ORCID 0009-0007-0245-0426 · RC2 · 29 December 2026

Three measurement sites share an unknown cubic drift. We choose nine visits before the timing errors are known and recompute positive averaging weights after observing the times. The criterion is the largest conditional variance of a site average, maximized over timing errors. We show that eight visits cannot suffice. For a specified spacing and error budget, a computer-assisted argument gives a continuous optimum of 0.520424973522969… in units of the single-observation variance. On a grid of step 1/n, six families cover every optimal five-time shape for all n ≥ 6. The threshold is sharp. For n ≥ 500 the same list covers all plans within 0.0003/n of the optimum. Each family uniquely minimizes the five-time score up to reflection on a set of resolutions of positive natural density, and asymmetric shapes are required with density 0.2190472…. A quadratic approximation to the optimal value has error at most 3/n³, yet at n=75 it selects a suboptimal family. We also determine the limiting distribution of the scaled variance loss.

## Files

- QSPACE-LIMITS-P1-R06-RC2.pdf contains the 14-page manuscript.
- QSPACE-LIMITS-P1-R06-RC2-Source.zip contains main.tex and phase.pdf.
- QSPACE-LIMITS-P1-R06-RC2.zip contains the verification programs, tables, numerical records and LaTeX source.

## Verification

Check the outer files with `sha256sum -c SHA256SUMS`. Extract the verification archive to a new directory. Follow its README to install the dependencies and run these commands inside that directory.

```sh
sha256sum -c SHA256SUMS
sh replay.sh
sh tolerance.sh
```

The last calculation checks all 3,084 comparisons in Section 13. The two exclusion arguments share the benchmark, phase cuts and candidate pool. External review is pending.

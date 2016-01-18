# Wiki for CAMM Project

## Unresolved Questions

+ How should we determine when a simulation has converged?  
  + In general, use multiple starts (chains) and convergence = when statistics from each chain appear to be drawn from same distribution (or the distribution comprised of all chains). Can compare ratio of empirical quantiles (e.g. 95% prob. intervals) and convergence occurs when ratio = 1 (Brooks & Gelman 1998).  
  + The primary pattern of interest is how species composition and diversity is related to environmental gradients.
    + Can use RDA to determine correlation between mutualist composition and environmental gradients then look for convergence in R2.
    + Can fit observed richness ~ env pattern to expected curve (gaussian if niche-optima are drawns from multivariate normal?) and then look for convergence in R2.



## Resolved Questions

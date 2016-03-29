# Wiki for CAMM Project

## Unresolved Questions
+ Given an observed meta-community, how do we calculate the probability that it arose from different sets of parameters, based on simulation results?
  + If summary statistics are independent...
  + If summary statistics are not independent, we will need to account for their correlation structure...   
+ How to portray/account for variance between runs from the same initial metacommunity (between chains) and variance between runs from different metacommunities with the same parameter values (between runs)?
  + Currently simulating 100 runs with 10 chains each for 1000 time steps.

## Research Questions  

+ Under stochastic assembly with no environmental limitation, are communities where multiple hosts share the same symbiont more likely to exhibit priority effects than communities without mutualism or where relationships are exclusive?
+ Some communities appear more volatile. Which ones and why?
+ Are patterns less distinct when using Gaussian distribution for niche optima? (I.e. assuming regional species pool is 


## Resolved Questions  

+ Should sites be chosen from a uniform or Gaussian distribution of environments?
  + *SOLUTION*: Niche optima currently chosen from uniform distribution, but also try Gaussian to see whether patterns are less distinct. Gaussian niche optima assumes that regional species pool is adapted to environments in the region.
+ How should we determine when a simulation has converged?
+ If the simulation is not expected to converge, then how should we compare the effects of changing parameters?
  + *SOLUTION*: Don't worry about strict convergence. Summarize aggregate behavior and variance of multiple simulation runs starting from same parameter set? Use 100 starts of the simulation and stop after set time point. Use distribution from multiple starts to determine simulation behavior under different parameterizations. 
  + In general, use multiple starts (chains) and convergence = when statistics from each chain appear to be drawn from same distribution (or the distribution comprised of all chains). Can compare ratio of empirical quantiles (e.g. 95% prob. intervals) and convergence occurs when ratio = 1 (Brooks & Gelman 1998).  
  + The primary pattern of interest is how species composition and diversity is related to environmental gradients.
    + Can use RDA to determine correlation between mutualist composition and environmental gradients then look for convergence in R2.
    + Rhat doesn't appear to converge, but R2 do get close together.
  + Theoretically, I'm not sure that the simulation will converge on one equilibrium. In some cases it looks like there may be multiple states where the community will sit for a long period of time before switching to a different state.
    + Think about solving this analytically in Mathematica or Matlab.


# 03 · Sampling and lexical access

[Course record](README.md) · [CGS698C- @ 58424e3fda](https://github.com/SriAswin2005/CGS698C-/tree/58424e3fda0f676077cd69ddf30044eccce04ed3) · 2026-12-13 · Level B

Compare the posterior of a word-frequency effect from a visual recognition experiment. solutions/final_solution.R uses the prior as the importance proposal, leaving likelihood weights after cancellation. A small number of dominant weights can make a large nominal sample uninformative. Compare effective sample size and the plotted β distribution with Metropolis–Hastings.

The second study varies HMC sample count, step size and the prior on μ. Read the μ and σ traces alongside marginal plots. Too large a step can degrade acceptance. Longer chains cannot by themselves fix poor exploration. Use the assignment data paths in the R script, then compare with the report and TeX solution.


## Evidence

- [Assignment 3/resources/Assignment-03.pdf](https://github.com/SriAswin2005/CGS698C-/blob/58424e3fda0f676077cd69ddf30044eccce04ed3/Assignment%203/resources/Assignment-03.pdf)
- [Assignment 3/resources/Linear-regression_4a070ea9-a4c8-4fa4-9275-0a4e757be9ee.r](https://github.com/SriAswin2005/CGS698C-/blob/58424e3fda0f676077cd69ddf30044eccce04ed3/Assignment%203/resources/Linear-regression_4a070ea9-a4c8-4fa4-9275-0a4e757be9ee.r)
- [Assignment 3/resources/ParameterEstimation.pdf](https://github.com/SriAswin2005/CGS698C-/blob/58424e3fda0f676077cd69ddf30044eccce04ed3/Assignment%203/resources/ParameterEstimation.pdf)
- [Assignment 3/resources/RegressionModels.pdf](https://github.com/SriAswin2005/CGS698C-/blob/58424e3fda0f676077cd69ddf30044eccce04ed3/Assignment%203/resources/RegressionModels.pdf)
- [Assignment 3/resources/audit.R](https://github.com/SriAswin2005/CGS698C-/blob/58424e3fda0f676077cd69ddf30044eccce04ed3/Assignment%203/resources/audit.R)
- [Assignment 3/resources/hmc_880abf6c-26c7-44e7-a117-0ced41736e8d.r](https://github.com/SriAswin2005/CGS698C-/blob/58424e3fda0f676077cd69ddf30044eccce04ed3/Assignment%203/resources/hmc_880abf6c-26c7-44e7-a117-0ced41736e8d.r)
- [Assignment 3/resources/mcmc_cda9bb7f-8670-446f-97bb-4bfa911d6568.r](https://github.com/SriAswin2005/CGS698C-/blob/58424e3fda0f676077cd69ddf30044eccce04ed3/Assignment%203/resources/mcmc_cda9bb7f-8670-446f-97bb-4bfa911d6568.r)
- [Assignment 3/resources/run_all.R](https://github.com/SriAswin2005/CGS698C-/blob/58424e3fda0f676077cd69ddf30044eccce04ed3/Assignment%203/resources/run_all.R)
- [Assignment 3/solutions/Assignment_3.tex](https://github.com/SriAswin2005/CGS698C-/blob/58424e3fda0f676077cd69ddf30044eccce04ed3/Assignment%203/solutions/Assignment_3.tex)
- [Assignment 3/solutions/final_solution.R](https://github.com/SriAswin2005/CGS698C-/blob/58424e3fda0f676077cd69ddf30044eccce04ed3/Assignment%203/solutions/final_solution.R)

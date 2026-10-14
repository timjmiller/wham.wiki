## Current Development
  * Expanded likelihood options for aggregate index/catch observations
    * Alternative log-normal and gamma distribution options allowing CV to be estimated larger than input CV.
    * Generalized gamma distribution
    * Allowing 0s when the index/survey was conducted but no individuals enter the samples.
      * Delta-distributions with the above for positive observations and Tweedie (Compound Poisson-Gamma) distribution options.
## Near term Development
  * Add tagging data observations
  * Merge growth branch into main and devel branches
  * Higher order AR process models (AR-k) options for all random effects
  * Mis-specified catch ([Perretti et al. 2020](https://academic.oup.com/icesjms/article-abstract/77/3/911/5804131))
## Wishlist
  * Continuous integration in workflow
  * Document each plot in `plot_wham_output`
  * Create summary text file for model configuration
  * `prepare_wham_input()` improvement: specify options using words instead of numbers (`recruit_model = "BevHolt"` instead of `3`)
  * Expand tests to more model configurations to reduce failure of R functions
  * Add diagnostic check for random effects model structure
  * Convert to RTMB?
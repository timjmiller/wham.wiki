## Workflow
  * continuous integration
## Other / minor
  * document each plot in `plot_wham_output`
  * create summary text file for model configuration
  * `prepare_wham_input()` improvement: specify options using words instead of numbers (`recruit_model = "BevHolt"` instead of `3`)
  * expand tests to more model configurations to reduce failure of R functions
  * Add diagnostic check for random effects model structure
## Major Extensions
  * Add tagging data observations
  * Merge growth branch into main and devel branches
  * Mis-specified catch ([Perretti et al. 2020](https://academic.oup.com/icesjms/article-abstract/77/3/911/5804131))
  * higher order AR process models (AR-k) for all random effects
  * Convert to RTMB?
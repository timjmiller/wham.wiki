1. ~~Ability to estimate Ecov_obs_sigma (1 val shared, each obs, each obs as RE)~~
2. ~~Simulate Ecov~~
3. ~~Forecasting/projections~~

    * ~~Recruitment options~~
    * ~~Plotting~~
    * ~~Check ref point calcs~~
    * ~~Add vignette~~
    * ~~Specify Ecov option~~

4. ~~Automated testing~~
5. ~~Time-varying selectivity (none, iid, ar1_a, ar1_y, 2dar1)~~
6. ~~Time-varying selectivity [ICES working group](https://github.com/ices-eg/wg_MGWG/tree/master/time-varying)~~
7. ~~2D AR1 deviations on M~~
8. ~~Ecov mortality (GSI, O'Leary et al. 2019)~~
9. ~~Time-varying / Ecov effects on NAA~~
10. Paper 1: Simulation tests + model description (CAPAM special issue)
11. Paper 2: 2D AR1 on NAA vs. M (Haikun's draft) 
12. Paper 3: ICES time-varying selectivity

## Medium-term

* fix error catching/reporting
* `self_test(mod, fix.re, n.sim)` function to simulate data and refit. Output: bias plots, process error estimates, convergence rate.
* OSA residuals for age compositions
* specify options using words instead of numbers (`recruit_model = "BevHolt"` instead of `3`)
* age comp model options in `prepare_wham_input()`

## Future

* Case studies
* Spatial EOF 
* Time-varying / Ecov effects on q
* AR-k Ecov process
* ~~toggle NAA options with `prepare_wham_input` (`NAA_re = "none"`, `"rec"`, or `"all"`)~~
* Shiny interface
* JSON input
* ~~Static webpage, [pkgdown](https://pkgdown.r-lib.org/)~~
* Comply with [FLOSS best practices](https://github.com/coreinfrastructure/best-practices-badge/blob/master/doc/criteria.md)
* Ecov finer time step than pop model
* Ensemble function to combine multiple WHAM model fits
* MSE functionality
* Better summary text file
* ICES data read in function


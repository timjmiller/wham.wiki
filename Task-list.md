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
10. Time-varying / Ecov effects on q
11. Paper 1: Simulation tests + model description (CAPAM special issue)
12. Spatial EOF 
13. OSA residuals for age compositions
14. Case studies

## Future?

* AR-k Ecov process
* specify options using words instead of numbers (`recruit_model = "BevHolt"` instead of `3`)
* ~~toggle NAA options with `prepare_wham_input` (`NAA_re = "none"`, `"rec"`, or `"all"`)~~
* Shiny interface
* JSON input
* ~~Static webpage, [pkgdown](https://pkgdown.r-lib.org/)~~
* Comply with [FLOSS best practices](https://github.com/coreinfrastructure/best-practices-badge/blob/master/doc/criteria.md)
* Ecov finer time step than pop model
* Ensemble function to combine multiple WHAM model fits


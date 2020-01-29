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
7. 2D AR1 deviations on NAA (Haikun's draft)
8. 2D AR1 deviations on M (CAPAM)
9. Paper 1: Simulation tests + model description
10. Spatial EOF
11. Ecov mortality (lines 1105-1121 ssm_10_rev.tpl, GSI fluke, O'Leary et al. 2019)
12. OSA residuals for age compositions
13. Case studies

## Future?

* AR-k Ecov process
* specify options using words instead of numbers (`recruit_model = "BevHolt"` instead of `3`)
* toggle NAA options with `prepare_wham_input` (`NAA_re = "none"`, `"rec"`, or `"all"`)
* Shiny interface
* JSON input
* Static webpage, [pkgdown](https://pkgdown.r-lib.org/)
* Comply with [FLOSS best practices](https://github.com/coreinfrastructure/best-practices-badge/blob/master/doc/criteria.md)
* Ecov finer time step than pop model


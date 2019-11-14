## High priority (before CAPAM)

1. ~~Ability to estimate Ecov_obs_sigma (1 val shared, each obs, each obs as RE)~~
2. ~~Simulate Ecov~~
3. ~~Forecasting/projections~~

    * ~~Recruitment options~~
    * ~~Plotting~~
    * ~~Check ref point calcs~~
    * ~~Add vignette~~
    * ~~Specify Ecov option~~

4. ~~Automated testing~~

## Next steps

5. AR-k Ecov process
6. Time-varying selectivity ([ICES working group](https://github.com/ices-eg/wg_MGWG/tree/master/time-varying))
7. Paper 1: Simulation study (outline, lit review)
8. Spatial EOF
9. Time-varying + Ecov mortality (lines 1105-1121 ssm_10_rev.tpl, GSI fluke, O'Leary et al. 2019)
10. OSA residuals for age compositions
11. Case studies

## Future?

* specify options using words instead of numbers (`recruit_model = "BevHolt"` instead of `3`)
* toggle NAA options with `prepare_wham_input` (`NAA_re = "none"`, `"rec"`, or `"all"`)
* Shiny interface
* JSON input
* Static webpage, [pkgdown](https://pkgdown.r-lib.org/)
* Comply with [FLOSS best practices](https://github.com/coreinfrastructure/best-practices-badge/blob/master/doc/criteria.md)
* Ecov finer time step than pop model




<!-- README.md is generated from README.qmd. Please edit that file -->

# ggsegYan <img src="man/figures/logo.png" align="right" height="138.5" />

<!-- badges: start -->

[![R-CMD-check](https://github.com/ggsegverse/ggsegYan/actions/workflows/R-CMD-check.yaml/badge.svg)](https://github.com/ggsegverse/ggsegYan/actions/workflows/R-CMD-check.yaml)
[![r-universe](https://ggsegverse.r-universe.dev/badges/ggsegYan.png)](https://ggsegverse.r-universe.dev/ggsegYan)
<!-- badges: end -->

Yan 2023 homotopic cortical parcellation atlases for the ggsegverse.
Includes 7-network and 17-network parcellations at resolutions from 100
to 1000 parcels.

## Installation

We recommend installing the ggseg-atlases through the ggseg
[r-universe](https://ggsegverse.r-universe.dev/#builds):

``` r
options(repos = c(
  ggsegverse = "https://ggsegverse.r-universe.dev",
  CRAN = "https://cloud.r-project.org"
))

install.packages("ggsegYan")
```

You can install this package from [GitHub](https://github.com/) with:

``` r
# install.packages("pak")
pak::pak("ggsegverse/ggsegYan")
```

## Yan 7-network (400 parcels)

``` r
library(ggseg)
library(ggseg.formats)
library(ggsegYan)
plot(yan7_400())
```

<img src="man/figures/README-yan7-400-1.png" style="width:100.0%" />

## Yan 17-network (400 parcels)

``` r
plot(yan17_400())
```

<img src="man/figures/README-yan17-400-1.png" style="width:100.0%" />

## Data source

Yan X, Kong R, Xue A, et al. (2023). Homotopic local-global parcellation
of the human cerebral cortex from resting-state functional connectivity.
*NeuroImage*, 273, 120010.



<!-- README.md is generated from README.qmd. Please edit that file -->

# ggsegMars <img src="man/figures/logo.png" align="right" height="138.5" />

<!-- badges: start -->

[![R-CMD-check](https://github.com/ggsegverse/ggsegMars/actions/workflows/R-CMD-check.yaml/badge.svg)](https://github.com/ggsegverse/ggsegMars/actions/workflows/R-CMD-check.yaml)
[![r-universe](https://ggsegverse.r-universe.dev/badges/ggsegMars.png)](https://ggsegverse.r-universe.dev/ggsegMars)
<!-- badges: end -->

MarsAtlas cortical and subcortical parcellation for the ggsegverse.

## Installation

We recommend installing the ggseg-atlases through the ggseg
[r-universe](https://ggsegverse.r-universe.dev/#builds):

``` r
options(repos = c(
  ggsegverse = "https://ggsegverse.r-universe.dev",
  CRAN = "https://cloud.r-project.org"
))

install.packages("ggsegMars")
```

You can install this package from [GitHub](https://github.com/) with:

``` r
# install.packages("pak")
pak::pak("ggsegverse/ggsegMars")
```

## Cortical atlas

``` r
library(ggseg)
library(ggseg.formats)
library(ggsegMars)

plot(marsatlas_cortical())
#> Warning: `marsatlas_cortical()` was deprecated in ggsegMars 1.1.0.
#> ℹ Please use `mars_cortical()` instead.
```

<img src="man/figures/README-cortical-1.png" style="width:100.0%" />

## Subcortical atlas

``` r
plot(marsatlas_subcortical())
#> Warning: `marsatlas_subcortical()` was deprecated in ggsegMars 1.1.0.
#> ℹ Please use `mars_subcortical()` instead.
```

<img src="man/figures/README-subcortical-1.png" style="width:100.0%" />

## Data source

Auzias G, Coulon O, Brovelli A (2016). MarsAtlas: A cortical
parcellation atlas for functional mapping. *Human Brain Mapping*, 37(4),
1573-1592.

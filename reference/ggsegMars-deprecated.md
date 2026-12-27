# Atlases renamed from `marsatlas_` to `mars_`

**\[deprecated\]**

The atlas prefix repeated the "atlas" in "MarsAtlas", which no other
ggsegverse package does. The atlases are now named after the
parcellation alone:

- `marsatlas_cortical()` is now
  [`mars_cortical()`](https://ggsegverse.github.io/ggsegMars/reference/mars_cortical.md)

- `marsatlas_subcortical()` is now
  [`mars_subcortical()`](https://ggsegverse.github.io/ggsegMars/reference/mars_subcortical.md)

The old names still return the same atlas, with a warning.

## Usage

``` r
marsatlas_cortical()

marsatlas_subcortical()
```

## Value

The renamed atlas, identical to what the new name returns.

## Examples

``` r
if (FALSE) { # \dontrun{
marsatlas_cortical()
marsatlas_subcortical()
} # }
```

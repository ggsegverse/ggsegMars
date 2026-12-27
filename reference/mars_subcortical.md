# MarsAtlas Subcortical Structures

Subcortical structures from the MarsAtlas parcellation, drawn on a grey
cortical silhouette for anatomical context. Contains 2D polygon geometry
and 3D meshes.

## Usage

``` r
mars_subcortical()
```

## Value

A
[ggseg.formats::ggseg_atlas](https://ggsegverse.github.io/ggseg.formats/reference/ggseg_atlas.html)
object (subcortical).

## References

Auzias G, Coulon O, Brovelli A (2016). MarsAtlas: A cortical
parcellation atlas for functional mapping.
[doi:10.1002/hbm.23121](https://doi.org/10.1002/hbm.23121)

## See also

Other ggseg_atlases:
[`mars_cortical()`](https://ggsegverse.github.io/ggsegMars/reference/mars_cortical.md)

## Examples

``` r
mars_subcortical()
#> 
#> ── mars_subcortical ggseg atlas ────────────────────────────────────────────────
#> Type: subcortical
#> Regions: 7
#> Hemispheres: left, right
#> Views: axial_2, coronal_2
#> Palette: ✔
#> Rendering: ✔ ggseg
#> ✔ ggseg3d (meshes)
#> ────────────────────────────────────────────────────────────────────────────────
#>     hemi      region            label     display
#> 1   left    thalamus    Left_Thalamus    Thalamus
#> 2   left     caudate     Left_Caudate     Caudate
#> 3   left    puttamen    Left_Puttamen    Puttamen
#> 4   left    pallidum    Left_Pallidum    Pallidum
#> 5   left hippocampus Left_Hippocampus Hippocampus
#> 6   left    amygdala    Left_Amygdala    Amygdala
#> 7   left   accumbens   Left_Accumbens   Accumbens
#> 8  right    thalamus   Right_Thalamus    Thalamus
#> 9  right     caudate    Right_Caudate     Caudate
#> 10 right    puttamen   Right_Puttamen    Puttamen
#> ... with 4 more rows
```

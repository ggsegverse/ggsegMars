# Changelog

## ggsegMars 2.0.1

- The package describes itself as part of the ggsegverse

## ggsegMars 2.0.0

- Both atlases are rebuilt with the current ggseg.extra pipeline as S7
  `ggseg_atlas` objects; `$` access no longer works, use the
  ggseg.formats accessors. `region` follows the label/region/display
  contract and `display` keeps the source spelling. Requires
  ggseg.formats \>= 0.0.4.9073
- The subcortical backdrop is the `aseg` cortical ribbon
  (`context_opts = list(silhouette = "aseg")`); the lateral sagittal
  view is dropped, `axial_2` and `coronal_2` draw all 14 structures

## ggsegMars 1.0.2

- Atlas 2D geometry migrated to the sf-optional `brain_polygons` format
  (`ggseg.formats` 0.0.3). The atlases now render without `sf` and its
  GDAL/GEOS/PROJ system libraries, enabling wasm and air-gapped
  installs. Plots are unchanged.

## ggsegMars 1.0.0

- Initial release with `marsatlas_cortical` and `marsatlas_subcortical`
  atlases as unified `ggseg_atlas` objects for the ggseg 2.0 ecosystem.

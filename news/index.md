# Changelog

## ggsegYan 2.0.1

- The package describes itself as part of the ggsegverse

## ggsegYan 2.0.0

- All `yan7_*` and `yan17_*` parcellations are rebuilt with the current
  ggseg.extra pipeline as S7 `ggseg_atlas` objects; `region` now follows
  the label/region/display contract and `display` keeps the source
  spelling. The geometry is also polished (simplified and smoothed),
  which makes the package markedly smaller. Requires ggseg.formats \>=
  0.0.4.9073.

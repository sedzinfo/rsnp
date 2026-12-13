# TODO

## Elsewhere

- **Grafana**: in the public "GitHub repositories" dashboard, the data link of the rsnp
  "CI workflows" panel still points to `https://github.com/sedzinfo/snp/actions`. It works
  through GitHub's redirect. In the JSON Model, replace `sedzinfo/snp/actions` with
  `sedzinfo/rsnp/actions`.

## Package

- The `Title` in DESCRIPTION is not in title case: "Plot standard normal distribution".

## Articles

- Examples (`vignettes/examples.Rmd`, lines 204-205) says "here IQ ranges one standard deviation
  wide", but only 70-84 and 115-129 are: 85-114 runs from z = -1 to z = 1, two standard
  deviations, and "<70" and "130+" run to the ends of the axis.

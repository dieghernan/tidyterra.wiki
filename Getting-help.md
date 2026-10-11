# Getting help

Use [GitHub Discussions](https://github.com/dieghernan/tidyterra/discussions) for usage questions and [GitHub Issues](https://github.com/dieghernan/tidyterra/issues) for reproducible bugs. Search the [official FAQ](https://dieghernan.github.io/tidyterra/articles/faqs.html) and existing discussions first.

Include:

- What you expected and what actually happened.
- The complete error or warning, including the first relevant installation error.
- A small, runnable example using package data or generated data.
- The relevant CRS, raster dimensions, layer names, and data types for spatial problems.
- Your package versions and `sessionInfo()`.

A starting example:

```r
library(terra)
library(tidyterra)
library(ggplot2)

r <- rast(system.file("extdata/volcano2.tif", package = "tidyterra"))

ggplot() + geom_spatraster(data = r)

sessionInfo()
```

Replace the plotting call with the smallest operation that reproduces the problem. If it only occurs with your data, share a small non-sensitive sample that retains the relevant CRS and structure, or explain how to generate one. For a rendering problem, include the code and a screenshot of the result.

You can also ask on [Stack Overflow with the tidyterra tag](https://stackoverflow.com/questions/tagged/tidyterra).

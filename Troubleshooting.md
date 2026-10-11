# Installation and spatial data

## tidyterra will not install or load

Start with the released version:

```r
install.packages("tidyterra", repos = "https://cloud.r-project.org")
library(tidyterra)
```

If installation fails, locate the **first dependency error** in the installation log. A final “non-zero exit status” message is a summary, not the underlying cause.

- Check your R version and the dependency requirements for the version you are installing. Development requirements can differ from those of the CRAN release.
- On Windows and macOS, use compatible CRAN binaries when available.
- On Linux, compiling `terra` and `sf` requires geospatial libraries and development headers, typically GDAL, GEOS, and PROJ. `sf` may also require UDUNITS2; use your distribution's package names and the dependencies' installation documentation.
- If a package update succeeded but an older version is still loaded, restart R. Inspect `.libPaths()` for multiple library locations.
- If the log says a repository index cannot be accessed, check repository configuration and network access before assuming the package does not exist.

Useful diagnostics:

```r
R.version.string
.libPaths()
packageVersion("tidyterra")
packageVersion("terra")
packageVersion("sf")
packageVersion("ggplot2")
```

Run `packageVersion()` only for installed packages. See the [terra installation guide](https://rspatial.github.io/terra/) and [sf installation guide](https://r-spatial.github.io/sf/).

## My layers do not line up

Inspect the coordinate systems, extents, and resolutions before plotting:

```r
library(terra)
library(tidyterra)
library(ggplot2)

r <- rast(system.file("extdata/volcano2.tif", package = "tidyterra"))
crs(r)
ext(r)
res(r)
```

For a plot with georeferenced layers, use `coord_sf(crs = ...)` to select the display projection. For analysis, transform the spatial objects into compatible coordinate systems with `terra::project()` and choose an appropriate raster template where alignment is needed.

**Assigning a CRS is not reprojection.** Setting `crs(x) <- ...` changes metadata without moving coordinates. Only assign a missing CRS when you know the original data's coordinate system. If the CRS is unknown, obtain it from the data provider first.

When resampling categorical rasters, choose a method suitable for categories, such as nearest-neighbor (`method = "near"`), rather than a method that interpolates numeric values.

## Operations are slow or use too much memory

Check the size of your raster:

```r
ncell(r)
nlyr(r)
as.double(ncell(r)) * nlyr(r)
```

tidyterra is intended to provide familiar tidyverse workflows. For large data, native terra operations can be more efficient. The package documentation gives fewer than 10,000,000 data slots (`ncell * nlyr`) as a rule of thumb, not a hard limit.

Select only the required layers and crop to the area of interest before costly operations. Avoid converting a large raster to a data frame unless the full table is needed. For plotting, reduce `maxcell` to trade display detail for speed; this does not reduce the raster used in earlier analysis steps.

## Columns or layers were renamed

tidyterra may repair duplicate names or names reserved for its spatial representation. A renaming message reports the replacement names. Inspect the object after conversion rather than continuing to reference the old name:

```r
names(r)
names(tibble::as_tibble(r))
```

See the “About layer/column names” section in [`as_tibble.SpatRaster()`](https://dieghernan.github.io/tidyterra/reference/as_tibble.Spat.html).

## The wrong filter function is called

Several packages export `filter()`. For spatial tidyverse workflows, call the generic explicitly:

```r
dplyr::filter(r, elevation > 100)
```

For time-series filtering, call `stats::filter()`. Explicit namespaces make the intended operation clear without relying on package loading order.

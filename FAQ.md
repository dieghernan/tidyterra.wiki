# Frequently asked questions

## Example data

The examples on this page use rasters shipped with tidyterra. Run this first:

```r
library(terra)
library(tidyterra)
library(ggplot2)

r <- rast(system.file("extdata/volcano2.tif", package = "tidyterra"))
```

## Why are missing values gray?

The default ggplot2 fill scale draws `NA` values in gray. Set `na.value` on the fill scale to make them transparent or give them a specific color:

```r
ggplot() +
  geom_spatraster(data = r) +
  scale_fill_viridis_c(na.value = "transparent")
```

This changes the display, not the raster values. See the [full example](https://dieghernan.github.io/tidyterra/articles/faqs.html#nas-remove).

## Why do my raster layers overlap?

A multilayer raster can draw several layers in the same panel. Select a layer explicitly or facet by `lyr`:

```r
multi <- rast(system.file("extdata/cyl_temp.tif", package = "tidyterra"))

# Plot one layer.
ggplot() + geom_spatraster(data = multi[[1]])

# Give each layer a separate panel.
ggplot() +
  geom_spatraster(data = multi) +
  facet_wrap(~lyr)
```

For a three-band image, use `geom_spatraster_rgb()` rather than plotting its bands as separate numeric layers.

## Why does my raster look coarse or blurry?

`geom_spatraster()` limits the displayed number of cells with `maxcell` (500,000 by default). Increasing it can preserve more detail at the cost of memory and rendering time:

```r
ggplot() + geom_spatraster(data = r, maxcell = 1000000)
```

For map tiles, also inspect the source resolution and CRS. Tiles are commonly supplied in EPSG:3857; reprojection can introduce additional resampling. If your RGB tiles are already in EPSG:3857, use:

```r
tile <- rast(system.file("extdata/cyl_tile.tif", package = "tidyterra"))

ggplot() +
  geom_spatraster_rgb(data = tile, maxcell = Inf) +
  coord_sf(crs = 3857)
```

`maxcell = Inf` disables the display cell limit, so use it cautiously with large rasters. Neither a larger limit nor a higher export DPI can restore detail absent from the original data. See [blurry tiles](https://dieghernan.github.io/tidyterra/articles/faqs.html#blurry-tiles).

## How do I remove degree labels from the axes?

For data with a CRS, use `coord_sf(datum = NA)` to label axes in the plot's coordinate system rather than longitude and latitude:

```r
ggplot() +
  geom_spatraster(data = r) +
  coord_sf(datum = NA)
```

The coordinate system determines the units; this setting does not convert degrees into meters. See [axis labels](https://dieghernan.github.io/tidyterra/articles/faqs.html#axis-degrees).

## How do I change the palette?

Use a fill scale matching the data type. For a continuous numeric raster:

```r
ggplot() +
  geom_spatraster(data = r) +
  scale_fill_whitebox_c(palette = "muted")
```

You can also use ggplot2 scales such as `scale_fill_viridis_c()`. For categorical data, use a discrete scale; a “Discrete value supplied to a continuous scale” error means the scale and mapped values do not match.

If the raster has a color table and you want a different numeric scale, inspect its categories first and use `use_coltab = FALSE` when appropriate. See [color tables](https://dieghernan.github.io/tidyterra/reference/scale_coltab.html).

## How do I label contours?

Use the same breaks for contour lines and labels:

```r
breaks <- seq(100, 200, 20)

ggplot() +
  geom_spatraster_contour(data = r, breaks = breaks) +
  geom_spatraster_contour_text(data = r, breaks = breaks)
```

Choose breaks within your raster's value range. A break with no matching contour cannot produce a label. See [contour labeling](https://dieghernan.github.io/tidyterra/articles/faqs.html#label-contour).

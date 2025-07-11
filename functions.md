Functions
================

# coastline.R

## make_coastline(region, scale, path): creates, returns, and saves the coastline for a given region

- region: bounding box region
  - nwa, gom
- scale: resolution
  - medium
- path: desired path to save coastline gpkg to
  - /mnt/s1/projects/ecocast/projects/gom-jellycast-dev/data/polygons

## read_coastline(region, scale, path): reads in a coastline

- region: bounding box region
  - nwa, gom
- scale: resolution
  - medium
- path: path to saved coastline
  - /mnt/s1/projects/ecocast/projects/gom-jellycast-dev/data/polygons

``` r
coastline = read_coastline(region = "nwa", 
                           scale = "medium", 
                           path = "/mnt/s1/projects/ecocast/projects/gom-jellycast-dev/data/polygons")
ggplot() +
  geom_sf(data = coastline, color = "black") +
  theme_minimal()
```

![](functions_files/figure-gfm/read_coastline-1.png)<!-- -->

## make_coastline_buffer(x, buffer, region, scale, path): creates, returns, and saves the coastline buffer for a given region

- x: coastline object
  - read_coastline()
- buffer: size of buffer (km)
  - 50000, 100000
- region: bounding box region
  - nwa, gom
- scale: resolution
  - medium
- path: desired path to save coastline gpkg to
  - /mnt/s1/projects/ecocast/projects/gom-jellycast-dev/data/polygons

## read_coastline_buffer(buffer, region, scale, path): reads in a coastline buffer

- buffer: size of buffer (km)
  - 50000, 100000
- region: bounding box region
  - nwa, gom
- scale: resolution
  - medium
- path: desired path to save coastline gpkg to
  - /mnt/s1/projects/ecocast/projects/gom-jellycast-dev/data/polygons

``` r
coastline_buffer = read_coastline_buffer(region = "nwa", 
                                  scale = "medium", 
                                  path = "/mnt/s1/projects/ecocast/projects/gom-jellycast-dev/data/polygons")
glimpse(coastline_buffer)
```

    ## Rows: 1
    ## Columns: 1
    ## $ geom <POLYGON [°]> POLYGON ((-73.23754 41.3787...

# extract.R

## extract_top_results(cfg, metric, n): use to extract the top n number of results of a metric from a single configuration

- cfg:configuration version
  - v0.015, v1.021
- metric: a summary statistic
  - mean, min, max
- n: number of top results to pull out
  - 1, 5, 10

## extract_summary(version): use to extract the summary statistics for all configurations in a single version

- version: version folder
  - v0, v1

## extract_im(version, v, date, model): return and display a prediction map

- version: version folder
  - v0, v1
- v: configuration version
  - v0.015, v1.021
- date: desired date
  - Sys.Date(), as.Date(“2025-07-01”)
- model: machine learning model
  - maxent, rf

## extract_accuracies(version, v, date, model): extract results for a configuration

- version: version folder
  - v0, v1
- v: configuration version
  - v0.015, v1.021
- date: desired date
  - Sys.Date(), as.Date(“2025-07-01”)
- model: machine learning model
  - maxent, rf

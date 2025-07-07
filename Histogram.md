Making Covariate Histograms
================

# Tutorial on creating histograms to analyze covariate data at presence and absence points

## 1. download packages

``` r
library(ggplot2)
library(lubridate)
```

## 2. read in configuration and initialize desired date

``` r
cfg = read_config("/mnt/s1/projects/ecocast/projects/gom-jellycast-dev/data/versions/v1/v1.015/v1.015.yaml")
target_date = as.Date("2025-07-01")
```

## 3. initialize configuration information

``` r
root = cfg[["root"]]
region = cfg[["region"]]
poly = read_coastline_buffer(buffer = 100000, path = "/mnt/s1/projects/ecocast/projects/gom-jellycast-dev/data/polygons")
species = cfg[["type"]]
duration = cfg[["duration"]]
variables = unlist(cfg[["predictors"]][["phy"]])
version = cfg[["version"]]
product = cfg[["product"]]
model = cfg[["model"]]
target_month = month(target_date)
```

## 4. prep observation points

### 4A. initialize presence and absence points

``` r
pts = make_obs_bkg(sp = species, random = TRUE)
```

    ## Warning: attribute variables are assumed to be spatially constant throughout
    ## all geometries

``` r
obs = pts$obs
bkg = pts$bkg
```

### 4B. filter observation points for the target date

``` r
month_obs = obs %>% 
  filter(month(date) == month(target_date))

month_bkg = bkg %>% 
  filter(month(date) == month(target_date))
```

## 5. prep environmental covariates

``` r
has_deptho = "deptho" %in% variables
if(has_deptho){
  variables = setdiff(variables, "deptho")
  deptho_path = file.path("/mnt/s1/projects/ecocast/coredata/copernicus", region, product, "static", "deptho.tif")
  deptho_rast = read_stars(deptho_path)
  names(deptho_rast) = "deptho"
}

x = write_covs(region = region, product = product, day = target_date, vars = variables)

if(has_deptho){
  deptho_rast = st_warp(deptho_rast, x)
  x = c(x, deptho_rast, along = NA_integer_, tolerance = 1e-6)
}
```

## 6. build data frame

``` r
df = write_df(x, month_obs, month_bkg)
```

## 7. plot histogram

``` r
ggplot(df, aes(x = thetao, fill = factor(presence))) +
  geom_histogram(bins = 30, alpha = 0.8, color = "black") +
  scale_fill_manual(values = c("0" = "grey70", "1" = "dodgerblue"),
                    labels = c("Absence", "Presence")) +
  facet_wrap(~ presence, ncol = 1, 
             labeller = as_labeller(c(`0` = "Absence", `1` = "Presence"))) +
  labs(
    title = paste("Stacked Histograms of SST (thetao) on", format(target_date, "%Y-%m-%d")),
    x = "Sea Surface Temperature (°C)",
    y = "Count",
    fill = "Observation"
  ) +
  theme_minimal() +
  theme(legend.position = "none")
```

![](Histogram_files/figure-gfm/unnamed-chunk-8-1.png)<!-- -->

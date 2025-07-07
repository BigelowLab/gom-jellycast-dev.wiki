Making Jellyfish Sighting Prediction Maps
================

# Tutorial on creating, saving, and displaying prediction maps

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
day_obs = obs %>% 
  filter(date == target_date)
  
day_bkg = bkg %>% 
  filter(date == target_date)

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

## 7. split train and test data

``` r
prep = prep_split(seed = cfg$seed %||% 123, data = df)
train = prep$train
test = prep$test
```

## 8. select model

### 8A. run maxent model

``` r
maxent_res = model_maxent(train, test)

maxent_pred = predict(maxent_res$model, newdata = x, type = "cloglog")
maxent_res$prediction_raster = maxent_pred

if (!is.null(cfg[["polygons"]])) {
  maxent_res$prediction_raster = st_crop(maxent_res$prediction_raster, sf::st_bbox(poly))
  maxent_res$prediction_raster = maxent_res$prediction_raster[poly]
}

# stars::write_stars(maxent_res$prediction_raster, file.path(maxent_dir, "predicted_distribution.tif"))

dist_plot = predicted_dist(maxent_res$prediction_raster, the_date = target_date, add_points = "all", day_obs = day_obs, day_bkg = day_bkg)
dist_plot
```

![](prediction_files/figure-gfm/unnamed-chunk-9-1.png)<!-- -->

### 8B. run random forest model

``` r
rf_res = model_rf(train, test)

df_covs = as.data.frame(x, xy = TRUE, na.rm = FALSE)
df_covs$pred = predict(rf_res$model, newdata = df_covs, type = "prob")[, "1"] 
    
rf_pred = x[1]  
rf_pred[[1]] = matrix(df_covs$pred, nrow = dim(x)[1], ncol = dim(x)[2])
names(rf_pred) = "predicted_distribution"
rf_res$prediction_raster = rf_pred
    
if (!is.null(cfg[["polygons"]])) {
  rf_res$prediction_raster = st_crop(rf_res$prediction_raster, sf::st_bbox(poly))
  rf_res$prediction_raster = rf_res$prediction_raster[poly]
}

# stars::write_stars(rf_res$prediction_raster, file.path(rf_dir, "predicted_distribution.tif"))

dist_plot = predicted_dist(rf_res$prediction_raster, the_date = target_date, add_points = "all", day_obs = day_obs, day_bkg = day_bkg)
dist_plot
```

![](prediction_files/figure-gfm/unnamed-chunk-10-1.png)<!-- -->

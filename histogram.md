Tutorial on creating histograms to analyze covariate data at presence
and absence points
================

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

    ## List of 11
    ##  $ root      : chr "/mnt/s1/projects/ecocast/projects/gom-jellycast-dev/data/versions/v1"
    ##  $ version   : chr "v1.015"
    ##  $ region    : chr "chfc"
    ##  $ polygons  : chr "coastline_buffer"
    ##  $ product   : chr "GLOBAL_ANALYSISFORECAST_PHY_001_024"
    ##  $ type      : chr "lionsmane"
    ##  $ duration  : chr "monthly"
    ##  $ predictors:List of 1
    ##   ..$ phy: chr [1:6] "vo" "uo" "so" "thetao" ...
    ##  $ seed      : int 123
    ##  $ model     :List of 2
    ##   ..$ maxent: logi TRUE
    ##   ..$ rf    : logi TRUE
    ##  $ evaluate  :List of 3
    ##   ..$ roc : logi TRUE
    ##   ..$ acc : logi TRUE
    ##   ..$ conf: logi TRUE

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

    ## List of 2
    ##  $ obs: sf [428 × 5] (S3: sf/tbl_df/tbl/data.frame)
    ##   ..$ source  : chr [1:428] "record" "record" "record" "record" ...
    ##   ..$ date    : Date[1:428], format: "2015-07-04" "2015-06-18" ...
    ##   ..$ type    : Named chr [1:428] "lionsmane" "lionsmane" "lionsmane" "lionsmane" ...
    ##   .. ..- attr(*, "names")= chr [1:428] "" "" "" "" ...
    ##   ..$ size    : num [1:428] NA NA NA NA NA NA NA NA NA NA ...
    ##   ..$ geometry:sfc_POINT of length 428; first list element:  'XY' num [1:2] -69.7 43.8
    ##   ..- attr(*, "sf_column")= chr "geometry"
    ##   ..- attr(*, "agr")= Factor w/ 3 levels "constant","aggregate",..: NA NA NA NA
    ##   .. ..- attr(*, "names")= chr [1:4] "source" "date" "type" "size"
    ##  $ bkg: sf [1,000 × 5] (S3: sf/tbl_df/tbl/data.frame)
    ##   ..$ source  : chr [1:1000] "record" "record" "record" "record" ...
    ##   ..$ date    : Date[1:1000], format: "2016-07-10" "2015-08-19" ...
    ##   ..$ type    : Named chr [1:1000] "lionsmane" "lionsmane" "lionsmane" "lionsmane" ...
    ##   .. ..- attr(*, "names")= chr [1:1000] "" "" "" "" ...
    ##   ..$ size    : num [1:1000] 15 NA 50 NA 45 NA 35 NA 30 25 ...
    ##   ..$ geometry:sfc_POINT of length 1000; first list element:  'XY' num [1:2] -72.3 40.9
    ##   ..- attr(*, "sf_column")= chr "geometry"
    ##   ..- attr(*, "agr")= Factor w/ 3 levels "constant","aggregate",..: NA NA NA NA
    ##   .. ..- attr(*, "names")= chr [1:4] "source" "date" "type" "size"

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

    ## List of 6
    ##  $ so    : num [1:415, 1:261] 26.8 26.9 26.7 26.2 25.3 ...
    ##  $ thetao: num [1:415, 1:261] 6.02 6.16 6.19 6.31 6.85 ...
    ##  $ uo    : num [1:415, 1:261] 0.0285 0.059 0.0759 0.1177 0.0803 ...
    ##  $ vo    : num [1:415, 1:261] -0.0521 -0.0213 0.146 0.2614 0.2478 ...
    ##  $ zos   : num [1:415, 1:261] -0.293 -0.297 -0.292 -0.278 -0.261 ...
    ##  $ deptho: num [1:415, 1:261] 77.9 92.3 92.3 77.9 47.4 ...
    ##  - attr(*, "dimensions")=List of 2
    ##   ..$ x:List of 7
    ##   .. ..$ from  : num 1
    ##   .. ..$ to    : num 415
    ##   .. ..$ offset: num -77
    ##   .. ..$ delta : num 0.0833
    ##   .. ..$ refsys:List of 2
    ##   .. .. ..- attr(*, "class")= chr "crs"
    ##   .. ..$ point : logi NA
    ##   .. ..$ values: NULL
    ##   .. ..- attr(*, "class")= chr "dimension"
    ##   ..$ y:List of 7
    ##   .. ..$ from  : num 1
    ##   .. ..$ to    : num 261
    ##   .. ..$ offset: num 56.7
    ##   .. ..$ delta : num -0.0833
    ##   .. ..$ refsys:List of 2
    ##   .. .. ..- attr(*, "class")= chr "crs"
    ##   .. ..$ point : logi NA
    ##   .. ..$ values: NULL
    ##   .. ..- attr(*, "class")= chr "dimension"
    ##   ..- attr(*, "raster")=List of 4
    ##   .. ..$ affine     : num [1:2] 0 0
    ##   .. ..$ dimensions : chr [1:2] "x" "y"
    ##   .. ..$ curvilinear: logi FALSE
    ##   .. ..$ blocksizes : int [1, 1:2] 415 4
    ##   .. .. ..- attr(*, "dimnames")=List of 2
    ##   .. ..- attr(*, "class")= chr "stars_raster"
    ##   ..- attr(*, "class")= chr "dimensions"
    ##  - attr(*, "class")= chr "stars"

## 6. build data frame

``` r
df = write_df(x, month_obs, month_bkg)
```

    ## Rows: 327
    ## Columns: 7
    ## $ so       <dbl> 30.16461, 30.38291, 27.35849, 30.08390, 27.67075, 30.28703, 3…
    ## $ thetao   <dbl> 16.89626, 14.53760, 18.08721, 17.35328, 15.28155, 14.97965, 1…
    ## $ uo       <dbl> 0.036106702, 0.095510863, -0.009667384, 0.045968540, -0.03856…
    ## $ vo       <dbl> 0.013694692, -0.029989939, 0.013157301, 0.019408075, -0.01586…
    ## $ zos      <dbl> -0.4329264, -0.4331127, -0.3627410, -0.4321986, -0.3780322, -…
    ## $ deptho   <dbl> 18.495560, 29.444731, 7.929560, 11.405000, 13.467140, 13.4671…
    ## $ presence <dbl> 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1…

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

![](histogram_files/figure-gfm/unnamed-chunk-13-1.png)<!-- -->

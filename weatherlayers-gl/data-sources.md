# Data Sources

WeatherLayers GL can be used either with custom self-hosted data or with WeatherLayers Cloud.

For integrating any custom data (NetCDF, GRIB), the data needs to be transformed by your backend server to a supported data type, data format and map projection.

### Data sources

* [WeatherLayers Cloud](../weatherlayers-cloud/) public data sources - NOAA (GFS, GFS Wave), Copernicus (CMEMS, CAMS)
* other public data sources - ECMWF, ICON, Copernicus (ERA5), ...
* commercial data sources
* custom data sources - your own data from scientific research

### Supported data types

* Uint8
  * quantized data into 256 possible values
  * lower precision, higher compression ratio for lower file size
  * recommended for visualization purposes
  * original data bounds need to be provided to unscale the data into the original data, see [Data Properties imageUnscale](layers/data-properties.md#imageunscale)
* Float16
  * original data rounded to about 3 significant digits, e.g. values between 512 and 1024 are rounded to 0.5
  * half the memory of Float32, no need to provide original data bounds
  * values are limited to ±65504
  * recommended for visualization purposes, if Uint8 is not precise enough
  * requires a browser with [`Float16Array`](https://caniuse.com/mdn-javascript_builtins_float16array) support, GeoTIFF files are loaded as Float32 in older browsers
* Float32
  * original data
  * better precision, lower compression ratio and larger file size
  * recommended for scientific purposes, or for use cases where exact values with no quantization errors are needed

### Supported data formats

* PNG, WebP (Uint8)
  * scalar - R channel
    * nodata - `0` in A channel
  * vector - RG channels
    * nodata - `0` in A channel
  * combined - RGB channels, see [Data Properties imageBands](layers/data-properties.md#imagebands)
    * nodata - `0` in A channel
* GeoTIFF (Uint8)
  * scalar - band 1
    * nodata - `0` in band 4, `0` in band 2 marked as alpha, e.g. with `gdalwarp -dstalpha`, or a nodata value set in the file, e.g. with `gdal_translate -a_nodata 0`, the value must not be used by valid data
  * vector - bands 1 and 2
    * nodata - `0` in band 4, `0` in band 3 marked as alpha, or a nodata value set in the file and used in both bands
  * combined - bands 1, 2 and 3, see [Data Properties imageBands](layers/data-properties.md#imagebands)
    * nodata - `0` in band 4, or a nodata value set in the file and used in all bands
* GeoTIFF (Float16, Float32)
  * scalar - band 1
    * nodata - `NaN` in band 1
  * vector - bands 1 and 2
    * nodata - `NaN` in bands 1 and 2
  * combined - bands 1, 2 and 3, see [Data Properties imageBands](layers/data-properties.md#imagebands)
    * nodata - `NaN` in bands 1, 2 and 3

### Supported projections

* equirectangular projection (EPSG:4326)

### Data transformation

Data transformation into a supported format can be done on your servers with GDAL.

See [gdal\_translate](https://gdal.org/programs/gdal_translate.html) for transformations between data types and data formats.

See [gdalwarp](https://gdal.org/programs/gdalwarp.html) for transformations between map projections.

See [gdal\_calc](https://gdal.org/en/stable/programs/gdal_calc.html) for calculations and [gdalbuildvrt](https://gdal.org/en/stable/programs/gdalbuildvrt.html) for merging files.

### Example – Temperature from GRIB to Uint8 PNG

Scale from \[213.15, 325.15] to \[0, 255], disable GDAL unit normalization from K to C:

{% code overflow="wrap" %}
```sh
gdal_translate -ot Byte -scale 213.15 325.15 0 255 --config GRIB_NORMALIZE_UNITS=NO temperature.grib temperature.png
```
{% endcode %}

WeatherLayers GL configuration:

* `imageType: WeatherLayers.ImageType.SCALAR`
* `imageUnscale: [213.15, 325.15]`

### Example – Temperature from GRIB to Float16 GeoTIFF

Store original data in 16 bits, disable GDAL unit normalization from K to C:

{% code overflow="wrap" %}
```sh
gdal_translate -ot Float32 -co NBITS=16 -co COMPRESS=DEFLATE --config GRIB_NORMALIZE_UNITS=NO temperature.grib temperature.tif
```
{% endcode %}

WeatherLayers GL configuration:

* `imageType: WeatherLayers.ImageType.SCALAR`

### Example – Temperature from GRIB to Float32 GeoTIFF

Store original data, disable GDAL unit normalization from K to C:

{% code overflow="wrap" %}
```sh
gdal_translate -ot Float32 -co COMPRESS=DEFLATE --config GRIB_NORMALIZE_UNITS=NO temperature.grib temperature.tif
```
{% endcode %}

WeatherLayers GL configuration:

* `imageType: WeatherLayers.ImageType.SCALAR`

### Example – Wind from GRIB to Uint8 PNG

Merge U and V files:

* R channel: U variable
* G channel: V variable
* B channel: anything, it's ignored, duplicating V variable is the easiest with GDAL, otherwise it would need a new separately created dataset with zeroes

{% code overflow="wrap" %}
```sh
gdalbuildvrt -separate wind.vrt wind_u.grib wind_v.grib wind_v.grib
```
{% endcode %}

Scale from \[-128, 127] to \[0, 255]:

{% code overflow="wrap" %}
```sh
gdal_translate -ot Byte -scale -128 127 0 255 wind.vrt wind.png
```
{% endcode %}

WeatherLayers GL configuration:

* `imageType: WeatherLayers.ImageType.VECTOR`
* `imageUnscale: [-128, 127]`

### Example – Wind from GRIB to Float16 GeoTIFF

Merge U and V files:

* band 1: U variable
* band 2: V variable

{% code overflow="wrap" %}
```sh
gdalbuildvrt -separate wind.vrt wind_u.grib wind_v.grib
```
{% endcode %}

Store original data in 16 bits:

{% code overflow="wrap" %}
```sh
gdal_translate -ot Float32 -co NBITS=16 -co COMPRESS=DEFLATE wind.vrt wind.tif
```
{% endcode %}

WeatherLayers GL configuration:

* `imageType: WeatherLayers.ImageType.VECTOR`

### Example – Wind from GRIB to Float32 GeoTIFF

Merge U and V files:

* band 1: U variable
* band 2: V variable

{% code overflow="wrap" %}
```sh
gdalbuildvrt -separate wind.vrt wind_u.grib wind_v.grib
```
{% endcode %}

Store original data:

{% code overflow="wrap" %}
```sh
gdal_translate -ot Float32 -co COMPRESS=DEFLATE wind.vrt wind.tif
```
{% endcode %}

WeatherLayers GL configuration:

* `imageType: WeatherLayers.ImageType.VECTOR`

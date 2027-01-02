# Data Properties

Data properties common for all layers.

#### `image`

Type: [`TextureData`](../types.md#texturedata), required

Data type can be either Uint8 (`Uint8Array`, `Uint8ClampedArray`), Float16 (`Float16Array`) or Float32 (`Float32Array`).

Data length must be `width * height * bandsCount`.

Supported bands count is `1`, `2` or `3`, or `4` with alpha in band 4 (Uint8 only). See [`imageType`](#imagetype), [`imageBands`](#imagebands) and [Data Sources](../data-sources.md).

For multi-band data, the expected format is Band Interleaved by Pixel (BIP). For example, for vector data with `u`, `v` values, the expected format is `[u1, v1, u2, v2, ...]`. See more details in [GDAL documentation](https://gdal.org/en/stable/user/raster_data_model.html#multiband-pixel-organization-interleave-metadata-item).

This is the format expected by the library, after decoding the image from the original file format. Decode the original file format either with [`loadTextureData`](../functions.md#loadtexturedata-url-string-cache-map-less-than-string-any-greater-than-or-false-default_cache-promis) or yourself.

<figure><img src="../../.gitbook/assets/band-interleaved-by-pixel.gif" alt="Band Interleaved by Pixel (BIP)"><figcaption><p>Band Interleaved by Pixel (Source: <a href="https://desktop.arcgis.com/en/arcmap/latest/manage-data/raster-and-images/bip-format-example.htm">ArcGIS Documentation</a>)</p></figcaption></figure>

#### `image2`

Type: [`TextureData`](../types.md#texturedata), optional

The subsequent data image. Used if `imageWeight > 0`.

See `image` for details.

#### `imageBleed`

Type: number, optional

Default: `0` (no bleed)

Distance in data image pixels by which edge values are extended into adjacent nodata. Useful for data with nodata over land, such as ocean data, where interpolation leaves a gap along coastlines. Recommended value is `3`.

The extended values are not original data. Place the layer below the basemap land to hide them.

#### `imageSmoothing`

Type: number, optional

Default: `0` (no smoothing)

Smoothing applied to the data. Increasing the smoothing is useful in case of rendering artifacts with low resolution data or if high detail is undesired. Maximal smoothing is unlimited.

#### `imageInterpolation`

Type: [`ImageInterpolation`](../types.md#imageinterpolation), values: `NEAREST`, `LINEAR`, `CUBIC`, optional

Default: `CUBIC`

`NEAREST` disables any interpolation, renders the data for a particular lng/lat location from the nearest available pixel. Raster layer is pixelizated.

`LINEAR` interpolates the data for a particular lng/lat location from four pixels using a linear interpolation. Provides a balance between smoothness and performance.

`CUBIC` interpolates the data for a particular lng/lat location from sixteen pixels using a cubic interpolation. Provides the best smoothness. Required for Contour layer with byte data format.

#### `imageWeight`

Type: number `0-1`, optional

Default: `0`

Interpolation weight between `image` and `image2`.

#### `imageType`

Type: [`ImageType`](../types.md#imagetype), values: `SCALAR`, `VECTOR`, optional

Default: `SCALAR` (for layers that support both scalar and vector data), `VECTOR` (for layers that support vector data only)

Image type, scalar or vector.

Default bands used by image type:

* scalar - band 1
* vector - bands 1 and 2, as vector components `u`, `v`

To use other bands, see [`imageBands`](#imagebands).

#### `imageBands`

Type: [`ImageBands`](../types.md#imagebands), optional

Default: `[1]` for `imageType: SCALAR`, `[1, 2]` for `imageType: VECTOR`

Bands of the image used as a scalar, or as vector components `u`, `v`. Bands are numbered from 1, same as in GDAL. In PNG and WebP, bands 1, 2 and 3 are the R, G and B channels.

Useful for sharing a single image with multiple variables between layers. For example, with wind speed in band 1, and wind `u`, `v` in bands 2 and 3:

```javascript
new WeatherLayers.RasterLayer({
  id: 'raster',
  image,
  imageType: WeatherLayers.ImageType.SCALAR,
  imageBands: [1],
  imageUnscale: [0, 50],
  // ...
});
new WeatherLayers.ParticleLayer({
  id: 'particle',
  image,
  imageType: WeatherLayers.ImageType.VECTOR,
  imageBands: [2, 3],
  imageUnscale: [-50, 50],
  // ...
});
```

Band 4 is always alpha and can't be selected.

#### `imageUnscale`

Type: [`ImageUnscale`](../types.md#imageunscale), optional

Default: `null` (no unscaling, the image contains the original data, e.g. 0-255 in Uint8 data)

Original data value bounds, used to unscale the data if the original data are scaled (quantized).

Supported if the data type is Uint8.

#### `imageMinValue`

Type: number, optional

Default: `null` (no limit)

Minimal value limit to render the data.

The value must be in the same units as the data image.

#### `imageMaxValue`

Type: number, optional

Default: `null` (no limit)

Maximal value limit to render the data.

The value must be in the same units as the data image.

#### `bounds`

Type: bounding box of minX, minY, maxX, maxY `[number, number, number, number]`, required

Original data bounding box.

Recommended value is `[-180, -90, 180, 90]` for a global image.

#### `minZoom`

Type: number `0-20`, optional

Default: `null` (no limit)

Minimal zoom limit to render the layer.

#### `maxZoom`

Type: number `0-20`, optional

Default: `13` (ContourLayer), `null` (other layers, no limit)

Maximal zoom limit to render the layer.

It's possible to override a lower default value to a higher value, but rendering artifacts may occur in high zoom levels due to a low precision.

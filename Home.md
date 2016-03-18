Fuente de datos: https://catalogodatos.gub.uy/dataset/seccionales-policiales-marzo-2016

***

# Conversión de ShapeFiles (.shp) a GeoJson:

## Instalar Geospatial Data Abstraction Library (GDAL):

### Linux
$ sudo apt-get install gdal-bin

### OSX
brew install gdal

## Conversión:
$ ogr2ogr -f GeoJSON -t_srs crs:84 seccionales.geojson seccionales.shp

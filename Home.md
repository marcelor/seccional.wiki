Fuente de datos: https://catalogodatos.gub.uy/dataset/seccionales-policiales-marzo-2016

***

Conversión de ShapeFiles (.shp) a GeoJson:

### Linux
$ sudo apt-get install gdal-bin
$ ogr2ogr -f GeoJSON -t_srs crs:84 bicicircuitos.geojson v_bi_bicicircuitos.shp

### OSX
brew install gdal
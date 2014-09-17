This is based on issue [#1506](https://github.com/opentripplanner/OpenTripPlanner/issues/1506)

I made tests on master with http://ruedigermoeller.github.io/fast-serialization/

All tests are made on
 Intel(R) Core(TM) i5-3570K CPU @ 3.40GHz 64 bit with 8 GB of memory of which 50% is free (one FF and Netbeans needs 4 GB of RAM)

Graph build time master Slovenia
```
real    1m6.558s
user    1m29.557s
sys     0m4.947s
File size: 173006442 (165MB)
With OSM of Slovenia and GTFS of Maribor and without Elevation data
OSM Size 741854134 (708MB) .osm
GTFS Size 886354 (866K)
```

Graph build time master Maribor
```
real    0m13.609s
user    0m23.867s
sys     0m0.507s
File size: 19919430 (19MB)
With OSM Maribor and GTFS of Maribor and without Elevation data
OSM Size 62386091 (60MB) .osm
GTFS Size 886354 (866K)
```

Graph build time master fast serialization Slovenia
```
real    1m5.240s
user    1m31.330s
sys     0m3.573s
File size: 151043817 (145MB)
With OSM of Slovenia and GTFS of Maribor and without Elevation data
OSM Size 741854134 (708MB) .osm
GTFS Size 886354 (866K)
```

Graph build time master fast serialization Maribor
```
real    0m11.599s
user    0m22.997s
sys     0m0.330s
File size: 17311379 (17MB)
With OSM Maribor and GTFS of Maribor and without Elevation data
OSM Size 62386091 (60MB) .osm
GTFS Size 886354 (866K)
```

Graph build is negligible faster with fast serialization. But is 13% smaller in Slovenia and Maribor case.
Fast serialization needs Java 1.7 but can be also made to work with 1.6 http://ruedigermoeller.github.io/fast-serialization/

This is made with drop in replacement Fast serialization, file size and speed can probably be improved because now reflection is used if there is no special FST serializers for classes and then Java serialization is used according to [Fast serialization wiki](https://github.com/RuedigerMoeller/fast-serialization/wiki/Serialization)
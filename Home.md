## Welcome to the OSM-Wold-Tiles wiki!

The first few zoom levels of Open Street Maps world tiles. 

These tiles where created with Maparative using the Open Street Maps data. 

They are whole Planet, zoom 1 to 10, in the format /{z}/{x}/{y}.png 

They are 256x256 pixel squares and in 32bit colour. 

I am sharing these here as due to the OSM Tile Server's rate limiting (about 3 tiles a second). 

It takes days to create these first few layers, as they do not change very often (continental drift, new civilization ... ) and to help reduce the load on the OSM Tile Servers. 

I (and i assume others) will want to be able to access them quicker with out having to wait days for the OSM Tile Server, do not need up to the minuet data for the first few zoom levels. 

They are not a great deal of data together, but they are quite important. 


### Data Size 

As a rule of thumb each layer is about 4 times the size of the layer before. 

Layer 1 - 40kb and 4 files

Layer 2 - 108kb and 16 files

Layer 3 - 350kb and 64 files 

Layer 4 - 1.7mb and 256 files

Layer 5 - 7.7mb and 1,024 files

Layer 6 - 25mb and 4,096 files

Layer 7 - 72mb and 16,384 files 

Layer 8 - 282mb and 65,536 files

So as you can see, 87,380 files downloading at 3.5 files a second, is about 7 hours downloading. But downloading 400mb, takes minuets. 

Layer 9 - 890mb and 262,657 files 

So, 350,037 files, 28 hours ... 


### How to use 

These work with Leaflet.js 


### Licence

The contents is is open data, licensed under the Open Data Commons Open Database License (ODbL) by the OpenStreetMap Foundation (OSMF). You are free to copy, distribute, transmit and adapt our data, as long as you credit OpenStreetMap and its contributors. If you alter or build upon our data, you may distribute the result only under the same licence. 

For more information https://www.openstreetmap.org/copyright 

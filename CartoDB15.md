## Big(ish) Data w/ Stuart Lynn

### Loading data
* Cartodb returns error when importing huge files

##### Using import API
* there's this curl command(!!!):
  * curl -v -F file=<filename> "<importurl>

##### Import script
* bit.ly/1RzX4Wd

##### Using GDAL
* ogr2ogr + a lot of configs stuff

##### ANOTHER WAY: SQL API
* Used in the workshop

### Create indexes
* you can add this just by running the query in the editor 
* ```CREATE INDEX <index name> on <table name>(<column name>)```
* ^^^ index on the column you query by

##### Fast text search
* add a couple of columns splitting words up 
* run search of these columns on name columns
* create index

##### Explain
* Tells us what the database is doing!
* ```EXPLAIN SELECT * FROM foo```

##### The spatial index
* calculates bounding boxes on geometry types, allows for fast spatial searches

##### Torque
* slow the time to 1, loads all the data as a tile (right?)

### Advanced processing

#### Options
1. QGIS
2. Python
3. SQL
4. PL/psql

#### QGIS
* install adapter in QGIS, load in Cartodb data
* do analysis
* export data to cartodb

#### Python
* 

#### PL/psql
* holy crap you can add functions to the editor

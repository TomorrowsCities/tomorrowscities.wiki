# Data Structures
Tomorrow's Cities Decision Support Environment (TCDSE) is capable of conducting different hazard scenarios on different infrastructures, hence it needs to use several layers with different data input/output formats.

Sample Dataset: [tcdse_sample_data.zip](https://drive.google.com/file/d/1HthdwrK0snqVUk0T_j2tHtLJoIyLFdKu/view?usp=drive_link)

## Storage Formats
**Tabular**
If the data does not contain geo-spatial information, then spreadsheet formats such as
Comma-Separated Values (*.csv) or Microsoft Excel (*.xlsx) can be used to store the data.

**GeoJSON**
The primary choice of the webapp to store geo-spatial information is GeoJSON for couple of reasons. 
First, unlike SHP format, it doesn't require auxillary files so it is easy to transfer or load
a GeoJSON file. Secondly, it is supported by QGIS and geopandas Python libraries. Another advantage is
that every GeoJSON is a text file and you can always look at the content by any text editor.

**GeoTIFF**
When the intensity measures are given as a mesh of rectangular grid, then the number of points to store 
can become very large. In those cases, the size of the GeoJSON files will be very large because GeoJSON is 
a text file and there will be redundant information. It is possible to compress a GeoJSON but a better 
approach is to use GeoTIFF files. GeoTIFF is useful because it is a raster file and moreover geo-spatial
context is already built-in in the format. Additionally GeoTIFF files are lot smaller than GeoJSON files.
Please note that GeoTIFF is only advised to represent intensity measures on a mesh grid. 

**Multi-band GeoTIFF**
GeoTIFF format also supports multiple bands which becomes handy when we want to store multiple
density maps in single TIF file. This is especially useful for using multiple spectral acceleration 
intensity maps. A good example for such a scenario
is to work with multiple spectral accelerations with different periods in earthquake damage assessment. PGA can be stored
in the first band, SA with 0.1 second period can be stored in the second band and so on. The important
thing is that the descriptions of the bands should be stored in the GeoTIFF.
In order to convey which band corresponds to which spectral acceleration period, the bands
in the GeoTIFF are labelled such as "PGA", "SA 0.3", "SA 1", etc.

## Layers
The layers supported by tomorrowcities are listed below.  In this section, we will cover all of them and provide information so that the users are able to generate data compatible to web application. Unless otherwise
mentioned, all geo-spatial layers have WGS 84 coordinate reference system with EPSG:4326.

* land use 
* building
* household
* individual
* intensity
* fragility
* vulnerability
* power nodes
* power edges

# Exposure
## Land Use

|areas |luf|densitycap|zoneid|floorarear|setback|avgincome|population|
|------|---|----------|------|----------|-------|---------|----------|
|92.735| 	Barren Land 	|0.0 	|1 	|0.0 	|0.0 	|None 	|0 |
|3350.7| 	Bush 	        |0.0 	|2 	|0.0 	|0.0 	|None 	|0 |
|998.704| 	Grass 	        |0.0 	|4 	|0.0 	|0.0 	|None 	|0 |

## Building
The building layer of the exposure is presented by a tabular data attached with the geometry of the buildings.

|zoneid| bldid | nhouse | residents | specialfac | expstr          | fptarea | geometry     | 
|------|-------|--------|-----------|------------|-----------------|---------|--------------|
|4     | 17    | 41     | 178       | 0          |RCi+HC+18s+ResCom| 111     | MultiPolygon |


where

* **zoneid (integer)** refers to the unique identifier of the zone that building is located in. The features of the corresponding zone is described in a dedicated land use table.
* **bldid (integer)** is a unique building identifier.
* **nhouse (integer)** is the number of household in that building.
* **residents (integer)** stores the number of individual live in the building.
* **expstr (string)** is the taxonomy of the building.
* **fptarea (float)** is the footprint area of the building.

## Household
Households are defined in a tabular format whose attributes are shown below:

|bldid|hhid|income|nind|commfacid|
|-----|----|------|----|---------|
|17   |12  |lowIncomeA|3|3643|

where

* **bldid (integer)** is the building identifier where the household is located in 
* **hhid (integer)** is the unique identifier for the household
* **income (string)** is the income level of the household
* **nind (integer)** is the number of individuals living in the household
* **commfacid (integer)** is the building identifier of the community facility. In Tomorrow's Cities, it is used to define the hospital associated with the household. 

## Individual
Individual layer is a tabular data which can be stored in Excel or JSON format.
The attributes are:

|hhid|individ|gender|age|head|eduattstat|indivfacid|
|----|-------|------|---|----|----------|----------|
|24448| 	1| 	2| 	8| 	1| 	3| 	-1|
|1 	|5552 	|2 	|2 	|8 	|1 	|4 	|-1 	|
|2 	|31586 	|3 	|2 	|9 	|1 	|5 	|-1 	|

where

* **hhid** refers to household identifier where the individual lives in.
* **individ** is the unique individual identifier
* **gender** is a categorical variable for gender: 1: male, 2:female
* **age** is the age category
* **head** is a binary feature indicating that the individual is the head of the household
* **eduattstat** is the education latest education level that is attained by the individual
* **indivfacid** is the facility (school or workspace) that the individual is associated with

## Road Nodes/Edges
Transportation network is represented by a set of nodes and edges which collectively forms a graph. While the roads are represented by edges of the graph, the nodes define the junction points of the roads. Both nodes and edges are represented by geo-spatial tabular data. The nodes are simply points on the map with unique identifiers denotes by **node_id**. An example is given below:


|node_id|geometry|
|-------|--------|
|296303961|POINT (82.7549479 27.8393877)|
|8396494961|POINT (82.7617764 27.8398332)|
|3353006532|POINT (82.9387728 27.8514946)|

where **node_id** is a unique identifier which is usually a some integer value, though it can be a string as long as the uniqueness is satisfied. The **node_id** attribute is usually populated with OpenStreetMap identifiers. If this is the case, one can query the nodes from OpenStreetMap APIs. For instance, the details about the first node (296303961) can be obtained from https://www.openstreetmap.org/node/296303961 

When it comes to edges of the road network, we need to use more attributes to describe the path from the nodes and meta-data of the physical structures defined by the edge. An example set of edges is given below:


|edge_id|from_node|to_node|length|bridge_type|geometry|
|-------|---------|-------|------|------|-----------|
|904081112|296303961|8396494961|127.163|null|LINESTRING (82.7549479 27.8393877, ..., 82.7617764 27.8398332)|
|123      |8396494961|3353006532|557.595|HWB2|LINESTRING (82.7617764 27.8398332, ..., 82.9387728 27.8514946)|


where
* **edge_id** is a unique identifier for the corresponding road joining two nodes. Similar to nodes, OpenStreetMap database is often used to denote the existing roads/edges. In this case, one can query the edge (in OpenStreetMap nomenclature it is a way). For instance for more information about the first edge one can visit https://www.openstreetmap.org/way/904081112. For the second edge, edge_id does not come from OpenStreetMap database, but this is ok as long as the uniquenes of edges are maintained. 
* **from_node** and **to_node** describe the endpoint nodes of the corresponding edge. These two attributes constructs the relation between nodes and edges. As such, from/to nodes should already be defined in the nodes table.
* **length** is an optional attribute to define the length of the edge. Currently this is an optional attribute and not used on the calculations. 
* **bridge_type** defines the structural type of the bridge if the corresponding edge is a bridge. If not, then the attribute is set to null. The users are free to use any string to define the bridge types as long as they match to the vulnerability string in the road fragility table (an example is given below) 
* **geometry** is a linestring joining **from_node** and **to_node**. Currenly only the information that the linestring joins two nodes is used in connectivity analysis. The exact shape of the linestring does not play a role in the computations.

### Road Fragility Table

|vuln_string|med_slight|med_moderate|med_extensive|med_complete|dispersion|
|-----------|----------|------------|-------------|------------|----------|
|HWB1	|0.40	|0.50	|0.70	|0.90	|0.6	 	 	 
|HWB2	|0.60	|0.90	|1.10	|1.70	|0.6	 	 	 
|HWB3	|0.80	|1.00	|1.20	|1.70	|0.6	 	

**vuln_string** must match **bridge_type** attribute of road edges. 	 


## Power Nodes/Edges
node_id|pwr_plant|n_bldgs|fl_vuln|eq_frgl  |ls_frgl|ls_susceptibility|fl_water_depth|geometry|
|-------|---------|-------|-------|--------|--------|-----------------|---------|----|
|1      |1        |None   |HasuzSS |ESS1   |LSS1    |low |0.05|POINT (36.80602 -1.31293)|
|2      |0        |0      |HazusPP |ESS1   |LSS1    |None|None|ePOINT (36.80302 -1.36646)|
|3      |0        |3      |HassusSS|ESS1   |LSS1    |high|0.1|POINT (36.80302 -1.36646)|

* **node_id** is a unique identifier for electrical power node.
* **pwr_plant** indicates that the power node is a generator/power source
when it is set to 1 or True.
* **n_bldgs** is used for the nodes which distributes electricity to the
neighboring building. If this attribute is a positive value then it will used
to distribute power to the neighbors. Such nodes are called *server* nodes.
* **fl_vuln** is the taxonomy string used in flood analysis. This has to map to the taxonomy string 
in the vulnerability.
* **eq_frgl** is the taxonomy used for the earthquake fragility. 
This should be one of the taxonomy string defined in the fragility data.
* **ls_frgl** is similar to *eq_frgl* except this is for landslide fragility.
* **ls_susceptibility** is an attribute to override the nearest neighbor approach during
landslide intensity measure calculation. By default landslide susceptibility of a structure
is determined by using nearest neighbor calculation. When this attribute is set to 'low', 'medium' or
'high', the nearest neighbor-based susceptibility is overwritten. This attribute becomes handy
when the density map does not cover the area where the power node is located in.
** **fl_water_depth** plays a similar role with **ls_susceptibility**. When the flood density map does
not cover the power nodes, then you can assign water depth levels (meters) to individual power nodes.
** **geometry** is simply a point in WGS84 coordinate reference system.

**Power Edges**
The minimum required attributes of the edges is shown below:

|edge_id|from_node|to_node|geometry|
|---------|-------|-------|--------|
|1        |2      |1   |LINESTRING (82.61515 27.80731, ...|
|2        |3      |1   |LINESTRING (82.72634 27.68782, ...|
|3        |1      |2   |LINESTRING (82.06824 27.80731, ...|

where **edge_id** is the unique identifier of the transmission line between any two nodes.
**from/to_node** attributes define the starting and ending nodes of the transmission line.
Finally comes the geometry as a line string. For transmission lines, no taxonomy information
is required.

# Hazard and Vulnerability

## Vulnerability
The engine has a built-in support for [Global Vulnerability Model (GVM)](https://github.com/gem/global_vulnerability_model) used in [Global Earthquake Model (GEM)](https://github.com/gem). 
GVM uses an XML format in which one can define several vulnerability functons. There are almost a thousand XML files in [GVM repository](https://github.com/gem/global_vulnerability_model) precomputed for hundred cities from all continents. When a user uploads an XML file conforming to GVM, the engine can parse, display and use it in the calculations.

The GVM's XML format is very simple. For demonstration purposes, we provide a short but structurally-complete one below. Please note that the values do not represent a real vulnerability function:

~~~xml
<?xml version="1.0" encoding="UTF-8"?>
<nrml xmlns="http://openquake.org/xmlns/nrml/0.5">
<vulnerabilityModel id="vulnerability_model" 
                    assetCategory="buildings" 
                    lossCategory="structural">
  <description>Example vulnerability model</description>

  <vulnerabilityFunction id="CR/LDUAL+CDL+DUM/H12/COM" dist="BT">
    <imls imt="SA(1.0)">0.05 0.1 1.2 2.3 5.2 6.6 8.38 15</imls>
    <meanLRs>1e-08 0.0001 0.002 0.06 0.14 0.19 0.6 0.99</meanLRs>
    <covLRs>1e-08 1e-08 1e-08 1e-08 0.62 0.53 1e-08 1e-08 </covLRs>
  </vulnerabilityFunction>

  <vulnerabilityFunction id="MUR+CLBRS/LWAL+DNO/H1/RES" dist="BT">
    <imls imt="SA(1.0)">0.04 0.2 1.2 2.3 5.2 6.4 9.38 15</imls>
    <meanLRs>1e-08 0.001 0.003 0.06 0.15 0.18 0.7 0.99</meanLRs>
    <covLRs>1e-08 1e-08 1e-08 1e-08 0.2 0.6 1e-08 1e-08 </covLRs>
  </vulnerabilityFunction>

  </vulnerabilityModel>
</nrml>
~~~

## Intensity Measures
Whether it is flood, earthquake or landslide, all hazard maps are given as GeoTIFF files with embedded coordinate reference system of EPSG:4326, WGS84. During internal calculations, GeoTIFF files are temporarily converted into GeoDataFrames to speed up merging processes with other layers. 

## Earthquake

### Density Maps
Earthquake density maps are usually provided by single-channel GeoTIFF files. Depending on the earthquake scenario,
there could be many density maps involved. In this case, they can be merged into multi-band GeoTIFF files and 
uploaded to the platform.

### Fragility/Vulnerability (Buildings)
The fragility curves for buildings are defined as a tabular format as follows:

| expstr    | minperiod | maxperiod | muds1_g | muds2_g | muds3_g | muds4_g | sigmads1 | sigmads2 | sigmads3 | sigmads4 | dirds1 | dirds2 | dirds3 | dirds4 |
|-----------|-----------|-----------|---------|---------|---------|---------|----------|----------|----------|----------|--------|--------|--------|--------|
| Adb+LC+LR | 0.00      | 9999      | 0.0165  | 0.128   | 0.227   | 0.462   | 0.371    | 0.326    | 0.328    | 0.346    | 0.07   | 0.15   | 0.50   | 1.00   |
| BrM+LC+LR | 0.00      | 9999      | 0.057   | 0.098   | 0.147   | 0.223   | 0.406    | 0.404    | 0.358    | 0.31     | 0.07   | 0.15   | 0.50   | 1.00   |
| RCi+LC+LR | 0.09 | 0.56 | 0.109 | 0.255 | 0.578 | 0.689 | 0.228 | 0.228 | 0.218 | 0.217 | 0.07 | 0.15 | 0.50 | 1.00 |  | Real |
| RCi+MC+LR | 0.10 | 0.57 | 0.137 | 0.633 | 1.577 | 2.016 | 0.223 | 0.223 | 0.223 | 0.223 | 0.07 | 0.15 | 0.50 | 1.00 |  | Real |

There are four cumulative density functions described by mudsX_g/sigmadsX where X is between 1 and 4. Minimum and maximum periods (seconds) are also defined in the minperiod/maxperiod columns.

### Fragility (Bridges)

| vuln_string | med_slight | med_moderate | med_extensive | med_complete | dispersion |
|-------------|------------|--------------|---------------|--------------|------------|
| HWB1        | 0.40       | 0.50         | 0.70          | 0.90         | 0.6        |
| HWB2        | 0.60       | 0.90         | 1.10          | 1.70         | 0.6        |
| HWB3        | 0.80       | 1.00         | 1.20          | 1.70         | 0.6        |
| HWB4        | 0.80       | 1.00         | 1.20          | 1.70         | 0.6        |
| HWB5        | 0.25       | 0.35         | 0.45          | 0.70         | 0.6        |
| HWB6        | 0.30       | 0.50         | 0.60          | 0.90         | 0.6        |


### Fragility (Power Nodes)
The fragility functions for the power node structures are defined as a tabular tabular data whose
attributes are shown below.

| vuln_string  |med_Slight | med_Moderate | med_Extensive | med_Complete | beta_Slight | beta_Moderate | beta_Extensive | beta_Complete |                                       description|
|--------------|-----------|--------------|---------------|--------------|-------------|---------------|----------------|---------------|--------------------------------------------------|
|       ESS1   |    0.15   |       0.29   |        0.45   |       0.90   |      0.70   |        0.55   |         0.45   |        0.45   | Low Voltage (115 KV) Substation (Anchored/Seis...|
|       ESS2   |    0.13   |       0.26   |       0.34    |      0.74    |     0.65    |       0.50    |        0.40    |       0.40    | Low Voltage (115 KV) Substation (Unanchored/St...|
|       ESS3   |    0.15   |       0.25   |       0.35    |      0.70    |     0.60    |       0.50    |        0.40    |       0.40    | Medium Voltage (230 KV) Substation (Anchored/S...|

**vuln_string** of the fragility curves should match **eq_vuln** field of the power nodes. Median and beta values of four fragility curves (slight, moderate, extensive and complete) are defined
in the same row. It is optional to add a description message.

## Landslide
For landslide calculation, we need to prepare two data files: susceptibility map and fragility curves.

### Susceptibility Map
It is a density map stored as a single-channel GeoTIFF file. The intensity measures are of char data type and contain these integers values:

* 0: no data
* 1: low susceptibility
* 2: medium susceptibility
* 3: high susceptibility

### Fragility for landslide hazard
The fragility for landslide hazard is a tabular data which 's closely linked to the building layer and landslide susceptibility map. A sample is given below,

| expstr | susceptibility | minor | moderate | severe | description |
|--------|----------------|-------|----------|--------|-------------|
Rci+HC | low | 0.025 | 0.05 | 0.1 |  
Rci+HC | medium | 0.0625 | 0.125 | 0.25 |  
Rci+HC | high | 0.125 | 0.25 | 0.5 |  
LSS1 | low | 0 | 0.01 | 0.02 | electrical power nodes
LSS1 | medium | 0.01 | 0.02 | 0.04 | electrical power nodes
LSS1 | high | 0.03 | 0.04 | 0.08 | electrical power nodes
roads | low | 0.0625 | 0.125 | 0.25 | any edge in road network
roads | medium | 0.125 | 0.25 | 0.5 | any edge in road network
roads | high | 0.25 | 0.5 | 1 | any edge in road network

where 
* **expstr** is the taxonomy strings of the buildings. For buildings, we only use material type and code level whereas for the power and road structures, it can be anything as long as they match exposure.
* **susceptibility** is a categorical variable that can take values of 'low', 'medium', or 'high'. These values should match the ones in the susceptibility map. 
* **minor**, **moderate**, and **severe** columns represent the trigger levels for each of which collapse probabilities are provided. For instance, when the rainfall is 'moderate', a building with 'Adb+HC+10s+Edu' taxonomy located in a 'low' susceptibility zone has a collapse probability of 2%.

## Displaying Data
There are two components in the webapp to visualize the uploaded data (1) map and (2) dataframe displayer. Any imported data is displayed on the layer displayer component, by default. If the data also contains a geo-spatial information in the geometry column, then the data is further displayed on the map. The following diagram summarizes how the data is displayed on the webapp platform.

![filters drawio](https://github.com/TomorrowsCities/tomorrowscities/assets/2515171/c7c8e5ba-00fb-4f23-9856-f2c355f593dd)

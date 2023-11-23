# Data Structures
Tomorrow's Cities Decision Support Environment (TCDSE) is capable of conducting different hazard scenarios on different infrastructures, hence it needs to use several layers with different data input/output formats.

## Storage Formats
**Tabular**
If the data does not contain geo-spatial information, then spreadsheet formats such as
Comma-Separated Values (*.csv) or Microsoft Excel (*.xlsx) can be used to store the data.

**GeoGSON**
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
intensity maps. In order to convey which band corresponds to which spectral acceleration period, the bands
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
* **fptarea (float)** is the footprint area.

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
* **eduattstat** is the education level
* **indivfacid** is the facility (school or workspace) that the individual is associated with

## Power Nodes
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
| vuln_string | med_Slight | med_Moderate | med_Extensive | med_Complete | beta_Slight | beta_Moderate | beta_Extensive | beta_Complete | description                                                         |
|-------------|------------|--------------|---------------|--------------|-------------|---------------|----------------|---------------|---------------------------------------------------------------------|
| ESS1        | 0.15       | 0.29         | 0.45          | 0.9          | 0.7         | 0.55          | 0.45           | 0.45          | Low Voltage (115 KV) Substation (Anchored/Seismic Components)       |
| ESS2        | 0.13       | 0.26         | 0.34          | 0.74         | 0.65        | 0.5           | 0.4            | 0.4           | Low Voltage (115 KV) Substation (Unanchored/Standard Components)    |
| ESS3        | 0.15       | 0.25         | 0.35          | 0.7          | 0.6         | 0.5           | 0.4            | 0.4           | Medium Voltage (230 KV) Substation (Anchored/Seismic Components)    |
| ESS4        | 0.1        | 0.2          | 0.3           | 0.5          | 0.6         | 0.5           | 0.4            | 0.4           | Medium Voltage (230 KV) Substation (Unanchored/Standard Components) |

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
<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:////Users/huseyin.kaya/Library/Group%20Containers/UBF8T346G9.Office/TemporaryItems/msohtmlclip/clip.htm">
<link rel=File-List
href="file:////Users/huseyin.kaya/Library/Group%20Containers/UBF8T346G9.Office/TemporaryItems/msohtmlclip/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:1.0in .75in 1.0in .75in;
	mso-header-margin:.5in;
	mso-footer-margin:.5in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl63
	{color:windowtext;
	text-align:center;
	vertical-align:top;}
-->
</style>
</head>

<body link=blue vlink=purple>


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



</body>

</html>


where 
* **expstr** is the taxonomy strings of the buildings. For buildings, we only use material type and code level whereas for the power and road structures, it can be anything as long as they match exposure.
* **susceptibility** is a categorical variable that can take values of 'low', 'medium', or 'high'. These values should match the ones in the susceptibility map. 
* **minor**, **moderate**, and **severe** columns represent the trigger levels for each of which collapse probabilities are provided. For instance, when the rainfall is 'moderate', a building with 'Adb+HC+10s+Edu' taxonomy located in a 'low' susceptibility zone has a collapse probability of 2%.
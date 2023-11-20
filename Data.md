# Exposure
## Building
The building layer of the exposure is presented by a tabular data attached with the geometry of the buildings.

|zoneid| bldid | nhouse | residents | specialfac | expstr          | fptarea | geometry     | 
|------|-------|--------|-----------|------------|-----------------|---------|--------------|
|4     | 17    | 41     | 178       | 0          |RCi+HC+18s+ResCom| 111     | MultiPolygon |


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
node_id|pwr_plant|n_bldgs|fl_vuln|eq_frgl  |ls_frgl|geometry|
|-------|---------|-------|-------|--------|--------|---------|
|1      |1        |None   |HasuzSS |ESS1   |LSS1    |POINT (36.80602 -1.31293)|
|2      |0        |0      |HazusPP |ESS1   |LSS1    |POINT (36.80302 -1.36646)|
|3      |0        |3      |HassusSS|ESS1   |LSS1    |POINT (36.80302 -1.36646)|

* **node_id** is a unique identifier for electrical power node.
* **pwr_plant** indicates that the power node is a generator/power source
when it is set to 1 or True.
* **n_bldgs** is used for the nodes which distributes electricity to the
neighboring building. If this attribute is a positive value then it will used
to distribute power to the neighbors. Such nodes are called *server* nodes.
* **fl_vuln** is the taxonomy string used for the structural power node building
in flood analysis.
* **eq_frgl** earthquake fragility
* **ls_frgl** landslide fragility

Finally comes
the geometry column which is simple a point coordinate in WGS84 coordinate
reference system.

# Hazard and Vulnerability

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

|expstr|susceptibility|minor|moderate|severe|description|
|------|--------------|-----|--------|------|-----------|
|Adb+HC| 	low   |0.01 	|0.02 	|0.03|          |
|Adb+HC|	low   |0.03 	|0.04 	|0.05|          |
|Adb+HC|	high  |0.06 	|0.08 	|0.09|          |
|LSS1  |        low   |0.02     |0.05   |0.02|power grid|

where 
* **expstr** is the taxonomy strings of the buildings. For buildings, we only use material type and code level whereas for the power and road structures, it can be anything as long as they match exposure.
* **susceptibility** is a categorical variable that can take values of 'low', 'medium', or 'high'. These values should match the ones in the susceptibility map. 
* **minor**, **moderate**, and **severe** columns represent the trigger levels for each of which collapse probabilities are provided. For instance, when the rainfall is 'moderate', a building with 'Adb+HC+10s+Edu' taxonomy located in a 'low' susceptibility zone has a collapse probability of 2%.
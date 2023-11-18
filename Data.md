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

# Hazard and Vulnerability/Fragility

## Landslide
For landslide calculation, we need to prepare two data files: susceptibility map and fragility curves.

### Susceptibility Map
Landslide susceptibility map is simply a collection of zones each of which has one of the susceptibility values of 'low', 'medium', or 'high'. The susceptibility attribute is a categorical variable. The format is suggested to be GeoJSON with WGS84 Coordinate Reference System (EPSG:4326).

|id|susceptibility|geometry|
|--|--------------|--------|
|0 |low           |MULTIPOLYGON (((82.66785 27.80147, 82.66906 27... |
|1 |medium        |MULTIPOLYGON (((82.60206 27.85078, 82.60202 27... |
|2 |low           |MULTIPOLYGON (((82.68074 27.79833, 82.68025 27... |
|3 |high          |MULTIPOLYGON (((82.62131 27.86873, 82.62120 27... |

### Fragility for landslide hazard
The fragility for landslide hazard is a tabular data which 's closely linked to the building layer and landslide susceptibility map. A sample is given below,

|expstr|susceptibility|minor|moderate|severe|
|------|--------------|-----|--------|------|
|Adb+HC+10s+Edu| 	low 	|0.01 	|0.02 	|0.03|
|Adb+HC+1s+Res |	low 	|0.03 	|0.04 	|0.05|
|Adb+HC+1s+ResCom|	high |0.06 	|0.08 	|0.09| 

where 
* **expstr** is the taxonomy strings of the buildings. For every unique taxonomy in the building layer, there should be a record in landslide fragility. 
* **susceptibility** is a categorical variable that can take values of 'low', 'medium', or 'high'. These values should match the ones in the susceptibility map. 
* **minor**, **moderate**, and **severe** columns represent the trigger levels for each of which collapse probabilities are provided. For instance, when the rainfall is 'moderate', a building with 'Adb+HC+10s+Edu' taxonomy located in a 'low' susceptibility zone has a collapse probability of 2%.
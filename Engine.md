# Flood
The core component used in flood vulnerability analysis depends on a mapping between water depths and relative damage on the structure. The shape of the damage curve depends on the typology of the structure, material type, height, code levels and the occupancy type. The Joint Research Centre (JRC) led by the European Commission provides technical reports and guidelines to generate such damage curves [1]. It is also always possible to make minor modification for special cases such as single store adobe buildings in Africa [2,3]. 

## Data Format for Flood Vulnerability
Flood vulnerability is a tabular data example of which is shown below: 

|expstr	|hw0	|hw0_5	|hw1	|hw1_5	|hw2	|hw3	|hw4	|hw5	|hw6 |
|-------|-----|-------|-----|-------|-----|-----|-----|-----|----|
|BrCfl+LC+1s+Res	|0.000	|0.660	|0.980	|1.000	|1.000	|1.000	|1.000	|1.000	|1.000
|S/LFM+DUM+LC+2s+Com	|0.000	|0.330	|0.490	|0.620	|0.720	|0.870	|0.930	|0.980	|1.000
|BrCfl+HC+3s+Res	|0.000	|0.220	|0.327	|0.413	|0.480	|0.580	|0.620	|0.653	|0.667

The exposure string in the first column (**expstr**) contains four components separeted by '+' symbol: material type, code level, number of storeys and the occupancy. The material type can also contain '+' symbol, therefore parsing is done from right to left. In the example below, for instance, the material type of the second curve is 'S/LFM+DUM'.

The tabular data can be provided to engine in two formats: Microsoft Excel or JSON both of which is ok. However, if 
there are thousands of records in your data, we recommend JSON since importing a JSON is much faster than importing a Microsoft Excel.

## Remarks
* In both JRC [1] and modified version by Englhardt et.al [2], the generated curves
do not depend on code levels of the structures. So any policy affecting code levels in flood damage assessment should find another way to change the damage states. See [policies](/docs/policies) for more information.


## References

* [1] Global flood depth-damage functions: Methodology and the database with guidelines, [link](https://publications.jrc.ec.europa.eu/repository/handle/JRC105688)
* [2] Englhardt, Johanna, et al. "Enhancement of large-scale flood risk assessments using building-material-based vulnerability curves for an object-based approach in urban and rural areas." Natural Hazards and Earth System Sciences 19.8 (2019): 1703-1722.  [link](https://nhess.copernicus.org/articles/19/1703/2019/nhess-19-1703-2019.pdf)
* [3] [Flood Vulnerability Generator](https://huggingface.co/spaces/hkayabilisim/flood_vulnerability_generator)

# Landslide
Trigger level selection becomes active when the user selects "landuse" hazard type. 
There are three pre-defined levels: minor, moderate, and severe. The fragility data 
should contain a column for each category.

## Algorithm
The algorithm starts with geo-spatial merge of susceptibility map and the building layer. 
For this purpose, **sjoin_nearest** function of GeoPandas is used. As a result of 
merging process, the buildings have susceptibility attribute. 

The merged tabular data is left joined with fragility data. In this merge, instead of using all minor, moderate
and severe columns, only the column matching to the trigger level is used. For instance, if the trigger level
is moderate, expstr, susceptibility,  and moderate columns are used. As a result of this merge, the buildings
now have collapse probabilities.

The next step is Monte-Carlo simulation. For each building, a random number between zero and one is picked.
If it is less than the building's collapse probability, then the damage state of the building is set to DS_COLLAPSED (4)
otherwise to DS_NO (0).

Then by using household, landuse and individual layers, the seven impact metrics are calculated.

Above process is repeated N times and the impact metrics are averaged. In the metric widgets 
these averaged impact metrics are displayed. 

In the map, and the layer displayer, however, the damage states of the buildings and other infrastructures are displayed 
according to the last Monte-Carlo random realization. However, the attributes metric1,...,metric7 denote the average 
over N random trials. 

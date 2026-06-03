### Preparing your data

Before using the Engine, prepare the input files required for the scenario you want to analyse. The platform works by combining hazard information, exposure data, and vulnerability or fragility data. Each file should be prepared in the expected format and should include the required attributes for the platform to recognise it correctly.

For a typical analysis, you should prepare:

* A hazard layer, such as flood intensity, earthquake intensity, or another supported hazard dataset.
* Exposure layers, such as buildings, land use, households, individuals, roads, or power infrastructure.
* A vulnerability or fragility file that defines how the exposed assets are affected by the selected hazard.
* Any supporting network files, such as road nodes, road edges, power nodes, or power edges, if the analysis includes infrastructure networks.
* For more details on data preparation and requirements, check the [Data](https://github.com/TomorrowsCities/tomorrowscities/wiki/3%E2%80%90Data) section.

Make sure that spatial files use the correct coordinate system and that tabular files include the required identifiers. For example, household records should be linkable to buildings, and individual records should be linkable to households or relevant facilities. If these relationships are missing or inconsistent, the Engine may load the files but may not be able to calculate all impact metrics.

Once the files are ready, open the [Engine](https://webapp.tomorrowscities.org/engine) page in the web application.

### Importing your files

After opening the Engine, start by loading the data needed for your analysis.

Use the data import area to add files to the platform. 

<img width="293" height="700" alt="Screen Shot 2026-06-02 at 22 20 00" src="https://github.com/user-attachments/assets/2e613256-028e-4269-916a-2471ca206fcc" />

You can either select available sample files from the cloud or upload your own prepared files. When using sample data from the cloud, open the relevant case-study folder and load the required files one by one. When using your own data, drag and drop the files into the upload area or use the file-selection option if available.

After each file is imported, wait until the loading process finishes before importing the next file. Large hazard layers, raster files, or network datasets may take longer to load.

As the files are loaded, the platform will attempt to classify them as specific layer types, such as buildings, land use, households, individuals, intensity, road nodes, road edges, power nodes, or vulnerability data.

Some files will appear directly on the map. For example, building, land-use, hazard, road, and power-network files are usually spatial layers and can be displayed visually. Other files, such as household, individual, vulnerability, or fragility tables, may appear only in the data table because they do not contain map geometry.

### Checking that the data has loaded correctly

Before running a calculation, check that the imported data appears as expected.

Use the map to confirm that spatial layers are displayed in the correct location. Zoom in and out to check whether the data aligns properly. If a building layer, hazard layer, road network, or land-use layer appears in the wrong location, the coordinate system or geometry may need to be corrected before continuing.

<img width="1105" height="428" alt="Screen Shot 2026-06-02 at 23 10 29" src="https://github.com/user-attachments/assets/8cc709a8-a8a4-4891-92aa-8d68d3ad0204" />

Use the layer controls to show and hide individual layers. This helps confirm which datasets have been loaded and whether they overlap correctly.

Use the data table to inspect the imported records. Select each imported layer and review a few rows to make sure that the expected columns and values are present. For tabular datasets, this is especially important because they may not be visible on the map.


https://github.com/user-attachments/assets/dddd5ce3-3cc9-4cf3-b422-c41f46055671



Before moving to the calculation step, confirm that all required layers for the selected scenario are present. For example, a building-level flood-impact analysis should include the building layer, flood intensity layer, vulnerability data, and any household or individual data needed for social-impact metrics.

### Selecting the analysis settings

Once the required files are loaded, open the settings area of the Engine.

Select the infrastructure type you want to analyse. Common options may include buildings, roads, or power infrastructure. The selected infrastructure determines which imported layers are used in the calculation and which outputs are generated.

By default, Webapp identifies the type of hazard based on the data input and highlights the hazard type. The hazard should match the vulnerability or fragility file you imported. For example, if you imported flood-depth data and a flood vulnerability file, select flood as the hazard type.

If the analysis requires additional assumptions, open the calculation parameters section. Review the available parameters before running the calculation. These include hazard-specific settings, damage thresholds, accessibility assumptions, or metric-related parameters.

<img width="241" height="593" alt="Screen Shot 2026-06-02 at 23 20 16" src="https://github.com/user-attachments/assets/44d9bf28-adae-4004-9219-81840aa98710" />

For earthquake scenarios, check that the selected intensity unit matches the unit used in the input data. For flood scenarios, review depth thresholds and other flood-related parameters. Incorrect parameter settings can produce misleading results even when the data files are loaded successfully.

### Running the calculation

After the data and settings are ready, click the calculation button to start the analysis.

While the calculation is running, wait for the process to complete. Do not refresh the page or remove layers during the calculation. Depending on the number of imported records and the size of the hazard data, the calculation may take some time.

When the calculation finishes, the platform updates the map, data tables, and result metrics. New output attributes may be added to the imported layers, such as damage state, affected status, accessibility status, or calculated impact values.

If no results appear, check whether all required files were loaded and whether the selected hazard and infrastructure settings match the imported data.

### Reviewing the results on the map

After the calculation completes, use the map as the first point of review.

The map allows you to inspect the spatial distribution of the results. Affected buildings, damaged infrastructure, hazard intensity areas, or impacted network elements may be shown as result layers. Use zoom and pan controls to move between the full study area and specific neighbourhoods or assets.


https://github.com/user-attachments/assets/6f8b5434-c518-447d-878b-f6e505b35c6a


Turn layers on and off to compare inputs and outputs. For example, you may hide the hazard layer to see affected buildings more clearly, or show both the hazard and exposure layers to understand where damage has occurred.

Click individual map features to inspect their attributes. This is useful when you want to understand the result for a specific building, road segment, power node, or other asset. The feature details may include the original input attributes together with the calculated output fields.

### Reviewing the results in tables

Use the data table to inspect the calculated results in more detail.

Select the relevant output layer or imported layer from the table controls. After a successful calculation, the table should include additional result fields. These fields may indicate damage state, affected status, access status, power status, or other calculated impact metrics depending on the selected scenario.

Review several records to confirm that the calculation produced reasonable outputs. For example, buildings located in high hazard-intensity areas should generally show higher impact than buildings outside the hazard area, depending on the vulnerability or fragility model used.

The table is also useful for checking relationships between datasets. For example, if household or individual impact metrics are missing, inspect whether the household and individual records are properly linked to the building or facility records.

### Reviewing metric outputs

After the calculation, review the metric widgets or summary outputs shown by the Engine.

<img width="1128" height="214" alt="Screen Shot 2026-06-02 at 23 31 54" src="https://github.com/user-attachments/assets/59f68ccb-2a29-4cdc-9e89-bc8919e17994" />

These metrics summarise the calculated impacts. Depending on the data and selected analysis type, the platform may show values such as affected population, displaced people, households without access to facilities, workers affected, children without access to education, buildings damaged, or infrastructure elements affected.

<img width="1475" height="511" alt="Screen Shot 2026-06-03 at 09 26 52" src="https://github.com/user-attachments/assets/e2c48511-78c3-413b-b516-10c5555704b1" />


When reviewing metrics, pay attention to the map extent. Some outputs may reflect the currently visible map area rather than the entire dataset. To review total results for the full study area, zoom out so that the complete area of interest is visible.

Use the metrics together with the map and data table. The metrics provide a summary, the map shows where the impacts occur, and the table provides the detailed records behind the results.

### Inspecting individual assets

For a more detailed review, inspect individual features directly on the map.

Click a building, road segment, node, or other visible feature to open its details. Use this view to check the calculated result for that specific asset.

For a building, the details may show whether it was damaged, its damage state, associated households, or related social-impact metrics.

For a road edge, the details may show whether the segment is damaged or whether it affects access to facilities.

For a power-network element, the details may show whether the node or connection is affected and whether dependent assets have lost service.

This step is useful for validating the results before exporting or reporting them.

### Adjusting the analysis and recalculating

If the results do not look correct, return to the settings and input data. Be aware that the Webapp computes as good as the quality of the datasets.

To enhance your results, check whether the right hazard type and infrastructure type were selected. Then make sure that your vulnerability functions are representative of the spatial extent. Review the calculation parameters and confirm that they match the scenario you intended to model. If necessary, correct the input files, reload them, or adjust the parameters.

After making changes, run the calculation again. The results should be reviewed again on the map, in the tables, and through the metric outputs.

Do not assume that changing a parameter automatically updates the results. After changing data or settings, run the calculation again to generate updated outputs.

CAUTION: Before running a new analysis or uploading data, hard refresh your browser to clear cache.

### Exporting the results

Once the results have been reviewed, export the outputs you need for reporting or further analysis.

<img width="1476" height="391" alt="Screen Shot 2026-06-03 at 09 34 21" src="https://github.com/user-attachments/assets/c2c3e9dc-8844-4409-b115-6c98cf917b25" />


Select the result layer you want to export. Choose the available export format, such as GeoJSON for spatial analysis or CSV for tabular analysis. Save the exported file locally.

Export only after the calculation has completed. If you export before running the calculation, the exported file may contain only the original input data and may not include calculated result fields.

After exporting, open the file in a GIS tool, spreadsheet, or analysis software to confirm that the expected output columns are included.

### Recommended user workflow

For a complete analysis session, follow this sequence:

1. Prepare the hazard, exposure, vulnerability, fragility, and network files required for the scenario.
2. Open the Engine.
3. Import all required files.
4. Check spatial layers on the map.
5. Check tabular layers in the data table.
6. Confirm that the platform has recognised the layers correctly.
7. Select the infrastructure type.
8. Select the hazard type.
9. Review calculation parameters.
10. Run the calculation.
11. Review the map outputs.
12. Review the result tables.
13. Review the summary metrics.
14. Inspect individual assets where needed.
15. Adjust settings or data if results need correction.
16. Recalculate if any changes are made.
17. Export the final result layers.
18. Save the exported outputs with a clear scenario name and date.

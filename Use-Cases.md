Summary:

|City      |Working Group |Infrastructure|Flood               |Earthquake           |Landslide         |
|----------|--------------|--------------|--------------------|---------------------|------------------|
|Nablus    |Women         |Building      |:heavy_check_mark:  |                     |                  |
|Rapti     |Madhesi       |Building      |:heavy_check_mark:  |                     |:heavy_check_mark:|
|          |              |Power         |:heavy_check_mark:  |:heavy_check_mark:(2)|:heavy_check_mark:|
|          |              |Road(1)       |:heavy_check_mark:  |:heavy_check_mark:(2)|:heavy_check_mark:|

(1) redacted data
(2) single-channel density


# Nablus
## Flood + Building

https://github.com/TomorrowsCities/tomorrowcities/assets/2515171/6c491b21-36ed-4370-93a1-f689d6ccbc60




# Rapti

## Flood + Building
1. Go to [Engine](https://hkayabilisim-app-engine.hf.space/engine)
2. Select "ENGINE" and then "DATA IMPORT" tabs.
<img width="844" alt="image" src="https://github.com/TomorrowsCities/tomorrowcities/assets/2515171/4758f1bf-79d7-4bb3-a914-623a817f71da">

3. In the "Sample Dataset" panel, double click "rapti" to browse engine-compatible data prepared for Rapti.
<img width="346" alt="image" src="https://github.com/TomorrowsCities/tomorrowcities/assets/2515171/fd9a28ca-9ac6-4fd8-a72e-938d773c203f">

4. Double click *flood_vulnerability.xlsx" to load the flood vulnerability data into the engine.
<img width="399" alt="image" src="https://github.com/TomorrowsCities/tomorrowcities/assets/2515171/9de5ecdf-d4cb-4ae3-a089-e4c94a5f1f62">

5. Make sure the content of the flood vulnerability pops up right under the map. Since there is no geo-spatial context, the data will not be shown in the map. By using the pagination, you can list all of the records.
<img width="754" alt="image" src="https://github.com/TomorrowsCities/tomorrowcities/assets/2515171/3aae7176-e2fd-430b-a5bb-4d0c19e2a689">

6. Double click *density_maps* to list the available density maps. 
<img width="348" alt="image" src="https://github.com/TomorrowsCities/tomorrowcities/assets/2515171/f6ef0af4-f9a7-4380-b20c-214e0f5eece3">

7. Double click one of the flood density maps to load. Wait for a few seconds for the loading process. In the meantime, you will see a progress below.
<img width="384" alt="image" src="https://github.com/TomorrowsCities/tomorrowcities/assets/2515171/458701f5-f906-441c-ae84-d45fae6724ec">

8. After loading, the density map will be displayed on the map. The intensity measures will also be displayed as a tabular data just below the map. When you navigate in the map, only the intensity measures in the bounded area will be shown.
<img width="650" alt="image" src="https://github.com/TomorrowsCities/tomorrowcities/assets/2515171/bd486e03-2f38-4c40-9f3f-22095aa323f4">

9. By using the checkbox on top of the map, you can hide/show the density map. For other layers you will import soon, there will be additional checkboxes. Hiding a layer has no effect in calculations.
<img width="222" alt="image" src="https://github.com/TomorrowsCities/tomorrowcities/assets/2515171/5d163eda-e072-4c4c-bae1-e90f45cdfed5">

10. Go up one level by double clicking "..".
<img width="353" alt="image" src="https://github.com/TomorrowsCities/tomorrowcities/assets/2515171/35ded7b4-51fb-45dd-afce-7fe54b8b7743">

11. Enter *madhesi* folder with double-click. Madhesi is one of the working groups in Rapti for which exposure data has been generated. 
<img width="300" alt="image" src="https://github.com/TomorrowsCities/tomorrowcities/assets/2515171/1b3fbb5f-0c79-471e-9df7-e94f94f18937">

12. Under this folder, load **building**, **household**, **individual**, and **landuse** layers in any order by double-clicking. When you double-click one of them, wait until the progress bar stopped before moving on the next layer.
<img width="302" alt="image" src="https://github.com/TomorrowsCities/tomorrowcities/assets/2515171/b561bbb4-859c-4663-89db-35630d3293c5">

13. At the end of this process, you will to additional layers on the map: **building** and **landuse**. And in the data display panel under the map, you will be able to browse all four layers. The **building** and the **landuse** tables will be filtered with respect to the visible region of the map whereas **household** and **individual** layers won't depend on the map. And on the right hand side, you can see a small information box listing the number of records in each imported layer.
<img width="1428" alt="image" src="https://github.com/TomorrowsCities/tomorrowcities/assets/2515171/d58ae905-0029-4320-9084-537b20da3860">

14. Select *SETTINGS* tab and select only **BUILDING** from Infrastructure and **FLOOD** from Hazard and click **CALCULATE**. And wait for the progress bar stop.
<img width="392" alt="image" src="https://github.com/TomorrowsCities/tomorrowcities/assets/2515171/0943a40c-6556-472e-9dc0-d24e54a234f1">

15. After the calculation, the impact metrics will appear right below the map. The metrics are region-specific so in order to see the overall metrics for the city, zoom out to see the entire exposure data. The metric widgets will be updated immediately.
<img width="799" alt="image" src="https://github.com/TomorrowsCities/tomorrowcities/assets/2515171/e4f40bad-4959-495b-89cb-e4cab7d7b9dd">

16. The definitions of the impact metrics will be displayed when you hover on the metrics. To learn more information about the metrics, click the help button right besides the metrics.
<img width="187" alt="image" src="https://github.com/TomorrowsCities/tomorrowcities/assets/2515171/9be46b2c-41e8-4612-b3a4-daa5da5f921a">

17. If you want to see which buildings are affected by the flood, first hide **landuse** and **intensity** layers to able to see buildings clearly. Then navigate around the map to detect the red-colored buildings. If you click one of them, the **DETAIL** panels will populate attributes of the selected building. The most important attribute is **ds** which indicates the damage state of the selected building. The impact metrics are also displayed in a building-level fashion. For instance **metric5** here is 2 which means that there are two households affected by the flood. 
<img width="729" alt="image" src="https://github.com/TomorrowsCities/tomorrowcities/assets/2515171/6f563309-f7ce-4662-8a0d-8f02a15e4ef6">

18. If want to export the damage states and the impact metrics, you can download building layer as a GeoJSON or CSV file.
<img width="463" alt="image" src="https://github.com/TomorrowsCities/tomorrowcities/assets/2515171/272c3019-28cc-4c0d-9ae4-f5d0ac65dd76">

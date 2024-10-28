
## Defining Charts Sources in Freeboard-SK

Freeboard-SK v2.12.0 and later provide the ability to create chart metadata entries for supported chart sources.

Once added, the charts become available within the charts list and can be displayed alongside any other existing charts.

Note: To use this functionality, the `resources-provider` plugin installed with the Signal K server must be enabled and the `charts` configuration enabled.

---
The following types of chart sources are supported:
- **WMTS** (Web Map Tile Server)
- **WMS** (Web Map Server)
- **JSON Sources** _(i.e. TileJSON, Mapbox Style)_

---

### Adding a Chart Source

To add a chart source: 
- Click the _Resourcce Layers_ button  and select _Charts_ to display the Chart List.
- Click the **+** button and choose the appropriate chart source type

![image](https://github.com/user-attachments/assets/de673919-82ef-4a01-985a-f392b9498f59)


---

#### Mapbox Style

To use a Mapbox Style JSON file as a source:
- Select _JSON Map Source_
- The **Add JSON Map Source** screen is displayed
- Enter the url to the mapbox style json file _(including the `access_token` query string if required.)_
- Click **->** to retrieve the file contents
- Once retrieved the following details are displayed:
  - Source: This indicates the type of JSON source and will read `Mapbox Style`
  - Name: The name of the map
  - Version: The file version
  - Layers: A list of the available layers

![image](https://github.com/user-attachments/assets/44d62f1a-bba5-4fd7-9840-453f35722bdb)

- Click **Save** to generate the chart metadata and save it to the Signal K server
- Once saved, a new chart source will appear in the chart list.



## TileJSON

To use a TileJSON file as a source:
- Select _JSON Map Source_
- The **Add JSON Map Source** screen is displayed
- Enter the url to the map TileJSON source
- Click **->** to retrieve the file contents
- Once retrieved the following details are displayed:
  - Source: This indicates the type of JSON source and will read `TileJSON`
  - Name: The name of the map
  - Version: The file version
  - Layers: A list of the available layers

![image](https://github.com/user-attachments/assets/08bfe954-3666-483c-be69-4ebb685c4657)

- Click **Save** to generate the chart metadata and save it to the Signal K server
- Once saved, a new chart source will appear in the chart list.


## WMTS

To use a WMTS map ource:
- Select _WMTS_
- The **Add WMTS Source** screen is displayed
- Enter the url that returns the `GetCapabilities.xml` data from WMTS server  
- Click **->** to retrieve the data
- Once retrieved, a list of the available layers is displayed

![image](https://github.com/user-attachments/assets/8784812e-514d-4677-a813-91d2a251d69b)

- Select one or more layers using the checkbox beside each entry.
- Click **Save** to generate metadata for each selected layer and save it to the Signal K server
- Once saved, a new chart source will appear in the chart list for each layer that was selected.

## WMS

To use a WMS map ource:
- Select _WMS_
- The **Add WMS Source** screen is displayed
- Enter the WMS host url  
- Click **->** to retrieve the data
- Once retrieved, a list of the available layers is displayed

![image](https://github.com/user-attachments/assets/c7e74c46-3279-4c3d-b370-0dbb88daecdc)

- Select one or more layers using the checkbox beside each entry.
- Click **Save** to generate metadata for each selected layer and save it to the Signal K server
- Once saved, a new chart source will appear in the chart list for each layer that was selected.

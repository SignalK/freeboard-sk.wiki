## Working with Resources

[Home](https://github.com/SignalK/freeboard-sk/wiki)

 ---

Freeboard supports all of the Signal K resource types defined in the specification:
- Routes
- Waypoints
- Charts
- Notes
- Regions

Freeboard requires that the Signal K server is able to service the `/signalk/v1/api/resources/<resource type>` paths accepting HTTP GET, PUT, POST and DELETE operations.

For the nodejs version of Signal K server this requires the `sk-resource-fs` plugin for:
- Routes
- Waypoints
- Notes
- Regions

and `@signalk/charts-plugin` for:
- Charts

Freeboard (when used with `sk-resources-fs`) also provides some additional functionality for _non Signal K standard_ resource paths.
This functionality falls into two main types:
1. __Tracks__
1. __ResourceSets__

To use this additional functionality you will need to:
- Ensure that the `sk-resources-fs` plugin has been configured to provide the necessary path(s) to host the resource data.
- The required resource paths have been enabled (selected) in Freeboard __Settings__.

_Note: Freeboard considers all enabled paths to contain `ResourceSets` except for the `tracks` path!_

### Tracks

If the `/signalk/v1/api/resources/tracks` path is present and enabled, this will present options to import and display Track data. 

Track data operations can be found:
- In the __Layers__ list: a __Tracks__ entry is displayed as an available resource type. Available tracks can be selected for display or removed from the server.
- When using the __Load from GPX__ or __Load from GeoJSON__ operations to import this file data as Signal K resources. 

### Resource Sets

_Under construction_




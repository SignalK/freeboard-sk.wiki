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
This functionality falls into the following resource types:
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

Data from all other resource paths that you enable in Freeboard __Settings__ will be treated as __ResourceSets__.

ResourceSets are a `non-standard` Signal K resource format that can be created to form collections of features that can be displayed in layers on the map. They are a JSON file with a specific structure which can be created using any text editor. 

The JSON structure chosen:
1. Aligns closely with the current Signal K resource specification
1. Adopts the use of GeoJSON `FeatureCollection`.

The ResourceSet file would be stored on the Signal K server in the folder used as the source for that path.

The file name should be a valid `uuid` (e.g. `0d95e282-3e1f-4521-8c30-8288addbdb69`).

A minimal file would consist of the following: 
```
{
   "type": "ResourceSet",
   "name": "My resource set name",
   "description": "Description of my resource set",
   "styles": { 
      "default": {
         "width": <number of pixels>,
         "stroke": "<valid css color value>",
         "fill": "<valid css color value>"
      }
   },
   "values": { 
      "type": "FeatureCollection",
      "features": [ ..GeoJSON Features... ]
   }
}
```

- __type__: (mandatory) Must contain the text `ResourceSet` to identify the payload correctly to Freeboard.
- __name__: (mandatory) Text containing the name of the ResourceSet (displayed when selecting which resources to display).
- __description__: (optional) Text describing the content of the ResourceSet (displayed when selecting which resources to display).
- __styles__: (mandatory) Object containing at minimum a _default_ style definition. User defined styles are placed in this section.
- __values__: (mandatory) Object containing a valid GeoJSON FeatureCollection.

### GeoJSON Features:

All of the defined GeoJSON feature types are supported and are defined as per the GeoJSON specification within the `FeatureCollection`.

To allow a feature to be displayed with a certain style ResourceSets allow styles to be assigned in three ways: 
1. Explicitly define the style within the feature `properties`.
2. Reference a style defined in the `styles` section.
3. Do not define an explicit style or reference a style, to have the `default` style will be applied to the feature.

__Example 1: Explicitly define a style__ using a `style` in `properties`
```
{
   ...
   "values": { 
      "type": "FeatureCollection",
      "features": [
         {
            "type": "Point",
            "geometry": { ... },
            "properties": {
               "style": {
                  "width": 10,
                  "stroke": "red",
                  "fill": "rgb(200,150,100)"
               }
            }
         }
      ]
   }
```

__Example 2: Reference a defined style__ using `styleRef` in `properties`
```
{
   ...
   "styles": { 
      "default": {
         "width": 2,
         "stroke": "black",
         "fill": "yellow"
      },
      "mypointstyle": {
         "width": 6,
         "stroke": "blue",
         "fill": "cyan"
      },
      "green_dashed_line": {
         "stroke": "green",
         "fill": "cyan",
         "width": 3,
         "lineDash": [5,5]
     }
   },
   "values": { 
      "type": "FeatureCollection",
      "features": [
         {
            "type": "Point",
            "geometry": { ... },
            "properties": {
               "styleRef": "mypointstyle"
            }
         }
      ]
   }
```

__Example 3: Use default style__
```
{
   ...
   "styles": { 
      "default": {
         "width": 2,
         "stroke": "black",
         "fill": "yellow"
      }
   },
   "values": { 
      "type": "FeatureCollection",
      "features": [
         {
            "type": "Point",
            "geometry": { ... },
            "properties": { }
         }
      ]
   }
```

### STYLE Attributes:

The following Style attributes are supported and are applied as follows:
```
"<styleId>": {
   "stroke": "green",
   "fill": "cyan",
   "width": 3, 
   "lineDash": [5,5]
}
```

- __stroke__: Describes the color of the pen used to draw the feature. For a line feature it would be the color of the line, for a point it would be the color of the bounding circle.
- __fill__: Describes the color used to fill a point feature or an area.
- __width__: For a line feature it represents the width of the line drawn. For a point feature it represents the radius of the circle drawn.
- __lineDash__: (Line features only) Used to draw a dashed line, supply an array of numbers to describe the length of the dash and the space between dashes. `e.g. [5,5] = dash 5px long, space of 5px to the next dash`




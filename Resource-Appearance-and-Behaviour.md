- [Overview](#overview)
- [Attributes](#attributes)
- [Supported Resources](#supported-resources)


## Overview

To Freeboard-SK supports a specific set of attributes (not defined defined in the Signal K specification) that can be defined in a resource's `properties` object to control styling and behaviour.

Defining these property attributes will determine how the resources appear on the map.

**Note:** Some attributes may only apply to specific resource types. See the [table](#supported-resources) below for details.

_Example: Note resource that is displayed with `marina` icon on the map._
```
{
   "name": "Note about a marina",
   "description": "A marina",
   "position":{
      "latitude":-35.19212620685538,
      "longitude":138.47524932755047
   },
   "properties": {
      "skIcon": "marina"
   }
}

```

## Attributes

### readOnly 

#### Definition
`readOnly: boolean`

Signifies that the resource metatdata should not be able to be changed by the client

#### Usage
```
{
   "readOnly": true
}
```


### skIcon

#### Definition
`skIcon: string`

String value containing the identifier of the Signal K icon to display on the map for this resource.

#### Usage
```
{
   "skIcon": "marina"
}
```
The value of this attribute ust be one of the following:

| Identifier | Type | 
|---         |---          |
| `anchorage` | POI        |
| `boatramp` |            |
| `bridge` | POI           |
| `business` | POI           |
| `dam` | POI           |
| `dock` |  CEVNI          |
| `ferry` | POI           |
| `hazard` |  POI          |
| `inlet` |  POI          |
| `lock` |   POI         |
| `marina` | POI           |
| `notice-to-mariners` | CEVNI           |
| `radio-call-point` | CEVNI           |
| `transhipment-dock` | CEVNI           |
| `turning-basin` | CEVNI           |



## Supported Resources

The following table details which resource types these attributes can be applied to.

| Attribute | Routes | Waypoints | Notes | Regions |
|---        |---     |---        |---    |---      |
| **readOnly** | N | N | Y | N |
| **skIcon** | N | N | Y | N |

- [Overview](#overview)
- [Attributes](#attributes)
- [Supported Resources](#supported-resources)
- [Waypoint Icons and Types](#waypoints)
- [Note Icons](#notes)


## Overview

To Freeboard-SK supports a specific set of attributes (not defined defined in the Signal K specification) that can be defined in a resource's `properties` object to control styling and behaviour.

Defining these property attributes will determine how the resources appear on the map.

Attributes may only apply to specific resource types. See the following table for details.

| Attribute | Routes | Waypoints | Notes | Regions |
|---        |---     |---        |---    |---      |
| **[readOnly](#readOnly)** | Y | Y | Y | Y |
| **[skIcon](#skIcon)** | N | Y | Y | Y <sup>*1</sup> |

_<sup>*1</sup> - Some skIcon values will affect Region style e.g. `hazard`, `notice-to-mariners`_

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
---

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
|---         |---   |
| `anchorage` | POI |
| `boatramp` | POI |
| `bridge` | POI |
| `business` | POI |
| `dam` | POI |
| `dive-site` | POI |
| `dock` |  CEVNI |
| `ferry` | POI |
| `fuel` | CEVNI |
| `hazard` |  POI |
| `inlet` |  POI |
| `lock` |   POI |
| `marina` | POI  |
| `navigation-stucture` | CEVNI |
| `notice-to-mariners` | CEVNI |
| `radio-call-point` | CEVNI |
| `transhipment-dock` | CEVNI |
| `tunnel` | CEVNI |
| `turning-basin` | CEVNI |
| `waterway-guage` | CEVNI |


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

---

### Waypoints

The waypoint type attribute is used to control the appearance of the waypoint on the screen when an `skIcon` attribute is not present.

#### Definition
`type: string`

String value containing the identifier of the Signal K icon to display on the map for the waypoint.

#### Usage
```
{
   "type": "start-boat"
}
```
The value of this attribute must be one of the following:

| Type | Description | 
|---         |---   |
| `empty string` or `undefined`| Default waypoint icon |
| `waypoint` | Default waypoint icon |
| `pseudoaton` | Pseudo AtoN entry |
| `whale` | Whale sighting |
| `pob` | Person overboard marker |
| `start-boat` | Racing: start boat |
| `start-pin` | Racing: start pin |


#### `skIcon` values by Waypoint `type` 


| Identifier | Type | 
|---         |---   |
| [see skIcon](#skIcon) | waypoint |
| `virtual-special` | pseudoaton |
| `virtual-danger` | pseudoaton |
| `virtual-north` | pseudoaton |
| `virtual-south` | pseudoaton |
| `virtual-east` | pseudoaton |
| `virtual-west` | pseudoaton |
| `virtual-port` | pseudoaton |
| `virtual-starboard` | pseudoaton |

---

### Notes

A note's appearance on the screen is determined by the `skIcon` attribute in it's `properties`.

The value should be the identifier of an icon listed in the [skIcon section](#skIcon) above.

#### Usage
```
{
   "properties": {
      "skIcon": "marina"
   }
}
```






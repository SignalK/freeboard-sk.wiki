# Freeboard-SK / Signal K Server v2

This page contains guidance for installing Freeboard-SK with Signal K server v2.

**Note: Freeboard-SK v2 requires Signal K server v2!**

Freeboard-SK v2 requires that the  Signal K server implements the following APIs:
1. Reources API
1. Course API

_To see these API specifications click on the `OpenAPI` menu option the Signal K Server v2 administration screen_.

## Pre-requisites

- Signal K server v2
- Version 2 of the `freeboard-sk-helper` plugin installed
- `Resources Provider (built-in)` plugin is enabled
- `sk-resources-fs` plugin is disabled or removed


## Installation

1. **Install `@signalk/freeboard-sk` v2.0.x from the AppStore.**

If `@signalk/freeboard-sk` v2.0.x is not available from the AppStore a pre-release version can be installed using the terminal by entering the following commands:
```
cd ~/.signalk
npm i @signalk/freeboard-sk@beta
```
2. **Install `freeboard-sk-helper` v2.0.x from the AppStore.**

If `freeboard-sk-helper` v2.0.x is not available from the AppStore a pre-release version can be installed using the terminal by entering the following commands:
```
cd ~/.signalk
npm i freeboard-sk-helper@beta
```

3. **Install `@signalk/course-provider` from the AppStore.**

If `@signalk/course-provider`is not available from the AppStore a pre-release version can be installed using the terminal by entering the following commands:
```
cd ~/.signalk
npm i @signalk/course-provider@beta
```

4. **Restart the Signal K server.**

## Configuration

Once installation is complete and the server has been restarted, the following configuration is required:

1. **Configure the `Resources Provider (built-in)` plugin.**

- To continue using existing resource data, a copy of the configuration used by the `sk-resources-fs` plugin can be used.

2. **Disable the following Course Data calculations in `signalk-derived-data` plugin configuration.**

- `Course DTG, XTE, BRG, etc `
- `Velocity Made Good towards next waypoint`


## FAQ

### Charts

The current `@signalk/charts-plugin` can be continued to be used but ensure **Chart API Version** is set to **1** in Freeboard-SK settings (under Resources).






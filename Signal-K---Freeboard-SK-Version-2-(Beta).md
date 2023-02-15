# Freeboard-SK / Signal K Server v2 (Beta)

This page contains guidance for installing Freeboard-SK with Signal K server v2.

**Note: Freeboard-SK v2 requires Signal K server v2!**

Freeboard-SK v2 requires that the  Signal K server implements the following APIs:
1. Reources API
1. Course API

_To see these API specifications click on the `OpenAPI` menu option the Signal K Server v2 administration screen_.

## Pre-requisites

- Signal K server v2
- `Resources Provider (built-in)` plugin is enabled (will be installed with `signalk-server v2`)
- `sk-resources-fs` plugin is disabled or removed
- `freeboard-sk-helper` is disabled or removed (Note: Freeboard-SK v2 now includes a plugin for helper functions)
- `@signalk/course-provider` plugin is installed (populates Course API `calcValues` to display XTE, DTG, TTG, etc. for active destination)


## Installation

1. **Install `@signalk/freeboard-sk v2.0.0-beta` from npmjs** by starting a terminal session and entering the following commands:
```
cd ~/.signalk
npm i @signalk/freeboard-sk@beta
```
2. **Install `@signalk/course-provider` from the AppStore.**

3. **Restart the Signal K server.**

## Configuration

Once installation is complete and the server has been restarted, the following configuration is required:

1. **Configure the `Resources Provider (built-in)` plugin.**

- To continue using existing resource data, enter the same path to your resource files set in the `sk-resources-fs` plugin and check the resourcetypes to enable.

2. **Disable the following Course Data calculations in `signalk-derived-data` plugin configuration.**

- `Course DTG, XTE, BRG, etc `
- `Velocity Made Good towards next waypoint`


## FAQ

### Charts

The current `@signalk/charts-plugin` can continue to be used but ensure **Chart API Version** is set to **1** in Freeboard-SK settings (under Resources).






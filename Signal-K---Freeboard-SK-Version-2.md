# Signal K / Freeboard  Version 2

This page contains guidance for using Freeboard-SK with Signal K version 2 beta.

Version 2 of Freeboard-SK is designed for use with Signal K server that implements the following version 2 features:
1. Reources API
1. Course API

Version 2 of the Signal K specification contains some changes to the `resources` definitions as well as a new `navigation/course` path which replaces the `navigation/courseGreatCircle` and `navigation/courseRhimbline` paths.

To see these API specifications click on the `OpenAPI` menu option the Signal K Server v2 administration screen.

## Pre-requisites

- Signal K version 2 beta installation
- If the `signalk-derived-data` plugin is installed disable any __course__ calculations from within the plugin configuration screen.
- If `freeboard-sk-helper` plugin is installed disable or remove it.
- If `sk-resources-fs` plugin is installed disable or remove it.
- In the `Plugin Config` screen, ensure the __Resources Provider (built-in)__ plugin is enabled, the desired resource types are enabled and the desired path is defined.

## Installation

To install Freeboard-SK v2, from within a terminal the Signal K server:
```
cd ~/.signalk
npm i @signalk/freeboard-sk@beta
```

For course calculations to be available the `course-data` plugin is required to be installed.
```
npm i @signalk/course-provider@beta
```

For alarms and experimental PyPilot support to be available an updated `freeboard-sk-helper` plugin is required to be installed.
```
npm i freeboard-sk-helper@beta
```

## FAQ

### Charts

The current `charts` plugin can be continued to be used.


### PyPilot integration

PyPilot integration is provided by the `freeboard-sk-helper` plugin.

___Pre-requisites:___
- __Experiments__ are enabled in the Freeboard-SK settings screen.
- `pypilot_web` is running on the PyPilot device
- The details of the PyPilot host are entered into the `freeboard-sk-helper` plugin settings.
- `course-data` plugin is installed and `Emit heading delta` is checked in plugin settings.

___Operation:___

When a destination is active in Freeboard-SK _(Active Route, Go to Waypoint, etc.)_ the course data is populated including the autopilot heading data. This emitted delta messages are used by PyPilot to set / steer the desired course.

By clicking on the course settings button you can display / set the __Auto-Pilot__ options.

- __Mode:__ displays the current PyPilot mode. This can be changed by selecting a new value from the drop-down list.
- __Auto-Pilot:__ operate the toggle to enable / disable the auto-pilot.



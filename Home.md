# Freeboard-SK FAQs

Find the answers to common issues here.

---

### Unable to save Routes and Waypoints
To be able to save resources such as Routes and Waypoints the Signal K server will need to support the `./signalk/v1/api/resources` paths for each resource type.

For Signal K node server this requires a plugin such as `sk-resources-fs`:

1. Install `sk-resources-fs` plugin.
1. Using `Server / Plugin Config` enable the required resource paths.
1. Restart the server.

__Note: More than one plugin may be configured to service the resources paths so ensure ONLY ONE plugin is configured to service resource paths!__ _(e.g. the `@signalk/simple-gpx` plugin will conflict with routes and waypoints provision)_

---

### Developing with Docker

Docker is a valuable tool for use during development.
[Check out some examples](https://github.com/SignalK/freeboard-sk/wiki/Developing-with-Docker)




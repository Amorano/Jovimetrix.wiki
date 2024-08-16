# VARIABLES

There are a number of environment variables that can be used to affect how `Jovimetrix` itself functions within the ComfyUI environment:

CONTROL | VARIABLE(S)
---|---
[LOGGER](#logger) | JOV_LOG_LEVEL
[IGNORING NODES](#ignore-nodes) | JOV_IGNORE_NODE
[DEVICE SCANNER](#device-scan) | JOV_SCAN_DEVICES
[HELP SYSTEM](#help-system) | JOV_DOC
[GLSL SHADERS](#glsl-shaders) | JOV_GLSL
[GIFSKI EXPORT](#gifski-export) | JOV_GIFSKI
[SPOUT](#spout) | JOV_SPOUT

# LOGGER

The logger can be controlled via the JOV_LOG_LEVEL variable. It can be set to one of the following, by name or value:

* TRACE (5)
* DEBUG (10)
* INFO (20)
* SUCCESS (25)
* WARNING (30)
* ERROR (40)
* CRITICAL (50)

The default is WARNING (30); i.e.:

`SET JOV_LOG_LEVEL=WARNING`

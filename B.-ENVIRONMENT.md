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

# SYSTEM DEVICE SCAN

Allows the system to auto-scan for any devices, so that it can populate the device list in the Stream Reader Node.

The [STREAM READER📺](https://github.com/Amorano/Jovimetrix/wiki/DEVICE#-stream-reader) is able to load media from local media, web media dna also system devices such as (virtual) web cameras and monitors. By default, the scan for web cameras is off.

If you wish to engage the auto-scan on ComfyUI start-up, set the JOV_SCAN_DEVICES variable to 1 or True.

`SET JOV_SCAN_DEVICES=1`

# GIFSKI EXPORT

If you have [GIFSKI](https://gif.ski/) installed you can enable the option for the Export Node to use GIFSKI when outputting frames.

You will need to add an environment var so it knows you have it installed and where:

`SET JOV_GIFSKI=[path to gifski]`

Once set the GIFSKI option should appear in the Export Node drop down list of output target formats.

# SPOUT
(WINDOWS ONLY)

If you are on Linux or Mac, `Spout` will not be installed from the requirements.txt.

By default, [Spout](https://leadedge.github.io/), a system for GPU accelerated sharing
of graphics between applications, is on for all platforms.

If you are on Mac or Linux, this will only amount to a message at startup about Spout not being used. When Spout is not found, the SpoutWriter node will not showup. In addition, the StreamReader node will not have Spout as an option from which to read stream data.

If you want to fully turn off the initial startup attempt to import Spout, you can use the environment variable:

`SET JOV_SPOUT=0`


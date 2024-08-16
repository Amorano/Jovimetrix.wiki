The main help system is made possible by [Mel Massadian](https://github.com/melMass). It is located on the top right of each node (?). This will present a window which is loaded from the [main help repository for Jovimetrix](https://github.com/Amorano/Jovimetrix-examples/)

# LOCAL BUILD

You can build all the help locally by loading Comfy and surfing to the local URL:

`http://127.0.0.1:8188/jovimetrix/doc`

This will build all the help stub files (.md) inside the main Jovimetrix folder under a folder named `_md`

If you wish to re-direct those outputs, you can set the ENV variable `JOV_DOC`.

For example:
`SET JOV_DOC=C:/dev/jvx/help`

You can also use the token: {name} in the path and it will be replaced with the name of the node, in case you wish to further categorize the output:

`SET JOV_DOC=C:/dev/jvx/help/{name}`
# COMFYUI MANAGER

If you have [ComfyUI Manager](https://github.com/ltdrdata/ComfyUI-Manager) installed, simply search for Jovimetrix and install from the manager's database.

# MANUAL INSTALL
Clone the repository into your ComfyUI custom_nodes directory. You can clone the repository with the command:
```
git clone https://github.com/Amorano/Jovimetrix.git
```
You can then install the requirements by using the command:
```
.\python_embed\python.exe -s -m pip install -r requirements.txt
```
If you are using a <code>virtual environment</code> (<code><i>venv</i></code>), make sure it is activated before installation. Then install the requirements with the command:
```
pip install -r requirements.txt
```
## SYSTEM DEVICE SCAN

Allows the system to auto-scan for any devices, so that it can populate the device list in the Stream Reader Node.

The [STREAM READER📺](https://github.com/Amorano/Jovimetrix/wiki/DEVICE#-stream-reader) is able to load media from local media, web media dna also system devices such as (virtual) web cameras and monitors. By default, the scan for web cameras is off.

If you wish to engage the auto-scan on ComfyUI start-up, set the JOV_SCAN_DEVICES variable to 1 or True.

`SET JOV_SCAN_DEVICES=1`

## GIFSKI EXPORT

If you have [GIFSKI](https://gif.ski/) installed you can enable the option for the Export Node to use GIFSKI when outputting frames.

You will need to add an environment var so it knows you have it installed and where:

`SET JOV_GIFSKI=[path to gifski]`

Once set the GIFSKI option should appear in the Export Node drop down list of output target formats.

## SPOUT
(WINDOWS ONLY)

If you are on Linux or Mac, `Spout` will not be installed from the requirements.txt.

By default, [Spout](https://leadedge.github.io/), a system for GPU accelerated sharing
of graphics between applications, is on for all platforms.

If you are on Mac or Linux, this will only amount to a message at startup about Spout not being used. When Spout is not found, the SpoutWriter node will not showup. In addition, the StreamReader node will not have Spout as an option from which to read stream data.

If you want to fully turn off the initial startup attempt to import Spout, you can use the environment variable:

`SET JOV_SPOUT=0`

# EXAMPLES

## WORKFLOW EXAMPLES

TBD

## VIDEO TUTORIALS

[![YouTube](./res/wiki/YouTube.svg)](https://www.youtube.com/channel/UCseaPIn-a2ji3LzVmnEF0Xw)

<!---------------------------------------------------------------------------->

# COMMUNITY

Everything here is made because I wanted to make it.
Everything you are looking for here that you cant find doesn't exist because I didn't make it.
If you feel like helping with text or code contributions, please pull and send me any PRs.

## CONTRIBUTIONS

Feel free to contribute to this project by reporting issues or suggesting improvements. Open an issue or submit a pull request on the GitHub repository.

## ACKNOWLEDGEMENTS
Thank you to all the creators and developers who make available their talent everyday to help everyone else.

## PROJECT SOURCES

This project uses code concepts from the following projects:

PROJECT | URL | LICENSE
---|---|---
MTB Nodes project | https://github.com/melMass/comfy_mtb | MIT
ComfyUI-Custom-Scripts project | https://github.com/pythongosssss/ComfyUI-Custom-Scripts | MIT
WAS Node Suite project | https://github.com/WASasquatch/was-node-suite-comfyui | MIT
rgthree-comfy project | https://github.com/rgthree/rgthree-comfy | MIT
FizzNodes project |  https://github.com/FizzleDorf/ComfyUI_FizzNodes | MIT

## COMFY DEVELOPERS & NODE MAKERS & COMMUNITY BUILDERS & ADDITIONAL THANKS!

Everyone mentioned here has been tireless in helping me, at some point, construct all the material in Jovimetrix.

THANK | YOU! | 💕
---|---|---
[comfy](https://github.com/comfyanonymous)|[Chris Goringe](https://github.com/chrisgoringe)|[Purz](https://github.com/purzbeats)
[pythongosssss](https://github.com/pythongosssss)|[melmass](https://github.com/melMass)|[Fizzledorf](https://github.com/Fizzledorf)
[Dr. Lt. Data](https://github.com/ltdrdata)|[Trung0246](https://github.com/Trung0246)|[Fannovel16](https://github.com/Fannovel16)
[Kijai](https://github.com/Kijai)|[WASasquatch](https://github.com/WASasquatch)|[MatisseTec](https://github.com/MatissesProjects)
[rgthree](https://github.com/rgthree)|[Suzue1](https://github.com/Suzie1)
<img width=250/>|<img width=250/>|<img width=250/>

<!---------------------------------------------------------------------------->

# WHY BUILD THESE NODES?

There are many ways to do composition and it is apparent that is a large portion of what Computer Vision - aka contemporaneous "A.I" - is invented to resolve.

While diffusers and latent hallucinations can make many amazing things at the moment, there is still a need to resolve final "frames" in something else, like one of the many free tools:
* [Krita](https://krita.org/en/) (2D)
* [Calvary](https://cavalry.scenegroup.co/) (motion graphics)
* [Davinci Resolve](https://www.blackmagicdesign.com/products/davinciresolve) (movie editing)

The main goal of Jovimetrix is to supplement those external workflows before the need to use them.

## TARGETS

* animation / motion graphics
* traditional image blending
* support masks as an image channel
* improved UX
** custom node colorization
** node favorites
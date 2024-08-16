# NODE REFERENCE

## CALC

| Node | Description |
|------|-------------|
| [🕵🏽 COMPARISON](https://github.com/Amorano/Jovimetrix/wiki/CALC#-comparison) | Compare two inputs: A=B, A!=B, A>B, A>=B, A<B, A<=B. |
| [✋🏽 DELAY](https://github.com/Amorano/Jovimetrix/wiki/CALC#-delay) | Delay traffic. Electrons on the data bus go round. |
| [🔰 LERP](https://github.com/Amorano/Jovimetrix/wiki/CALC#-lerp) | Interpolate between two values with or without a smoothing. |
| [🌟 OP BINARY](https://github.com/Amorano/Jovimetrix/wiki/CALC#-op-binary) | Perform a Binary Operation on two inputs. |
| [🎲 OP UNARY](https://github.com/Amorano/Jovimetrix/wiki/CALC#-op-unary) | Perform a Unary Operation on an input. |
| [😵 SWIZZLE](https://github.com/Amorano/Jovimetrix/wiki/CALC#-swizzle) | Interpolate between two values with or without a smoothing. |
| [⏱ TICK](https://github.com/Amorano/Jovimetrix/wiki/CALC#-tick) | Periodic pulse exporting normalized, delta since last pulse and count. |
| [🧬 VALUE](https://github.com/Amorano/Jovimetrix/wiki/CALC#-value) | Create a value for most types; also universal constants. |
| [🌊 WAVE GENERATOR](https://github.com/Amorano/Jovimetrix/wiki/CALC#-wave-generator) | Periodic and Non-Periodic Sinosodials. |

## COMPOSE

| Node | Description |
|------|-------------|
| [🕸️ ADJUST](https://github.com/Amorano/Jovimetrix/wiki/COMPOSE#%EF%B8%8F-adjust) | Blur, Sharpen, Emboss, Levels, HSV, Edge detection. |
| [⚗️ BLEND](https://github.com/Amorano/Jovimetrix/wiki/COMPOSE#%EF%B8%8F-blend) | Applies selected operation to 2 inputs with optional mask using a linear blend (alpha). |
| [👁‍🗨 COLOR BLIND](https://github.com/Amorano/Jovimetrix/wiki/COMPOSE#-color-blind) | Simulate color blindness effects on images. |
| [💞 COLOR MATCH](https://github.com/Amorano/Jovimetrix/wiki/COMPOSE#-color-match) | Project the colors of one image onto another or use a predefined color target. |
| [🛞 COLOR THEORY](https://github.com/Amorano/Jovimetrix/wiki/COMPOSE#-color-theory) | Generate complimentary, triadic and tetradic color sets. |
| [✂️ CROP](https://github.com/Amorano/Jovimetrix/wiki/COMPOSE#%EF%B8%8F-crop) | Clip away sections of an image and back-fill with optional color matte. |
| [🤿 FILTER MASK](https://github.com/Amorano/Jovimetrix/wiki/COMPOSE#-filter-mask) | Create masks based on specific color ranges within an image. |
| [⬇️ FLATTEN](https://github.com/Amorano/Jovimetrix/wiki/COMPOSE#%EF%B8%8F-flatten) | Combine multiple input images into a single image by summing their pixel values. |
| [🇲🇺 GRADIENT MAP](https://github.com/Amorano/Jovimetrix/wiki/COMPOSE#-color-match) | Remaps gradient to the input image. |
| [🫂 PIXEL MERGE](https://github.com/Amorano/Jovimetrix/wiki/COMPOSE#-pixel-merge) | Combine 3 or 4 inputs into a single image. |
| [💔 PIXEL SPLIT](https://github.com/Amorano/Jovimetrix/wiki/COMPOSE#-pixel-split) | Splits images into constituent R, G, B, and A channels. |
| [🔃 PIXEL SWAP](https://github.com/Amorano/Jovimetrix/wiki/COMPOSE#-pixel-swap) | Swap pixel values between images. |
| [➕ STACK](https://github.com/Amorano/Jovimetrix/wiki/COMPOSE#-stack) | Union multiple latents horizontal, vertical, or in a grid. |
| [📉 THRESHOLD](https://github.com/Amorano/Jovimetrix/wiki/COMPOSE#-threshold) | Clip an input based on a midpoint value. |
| [🏝️ TRANSFORM](https://github.com/Amorano/Jovimetrix/wiki/COMPOSE#-transform) | Translate, Rotate, Scale, Tile, Mirror, Re-project and invert an input. |

## CREATE

| Node | Description |
|------|-------------|
| [🟪 CONSTANT](https://github.com/Amorano/Jovimetrix/wiki/CREATE#-constant) | Create a single RGBA block of color. Useful for masks, overlays, and general filtering. |
| [🍩 GLSL](https://github.com/Amorano/Jovimetrix/wiki/CREATE#-glsl) | GLSL Shader support. |
| [✨SHAPE GENERATOR](https://github.com/Amorano/Jovimetrix/wiki/CREATE#-shape-generator) | Generate polyhedrons for masking or texture work. |
| [📻 STEREOGRAM](https://github.com/Amorano/Jovimetrix/wiki/CREATE#-stereogram) | Generates false perception 3D images from 2D input aka magic eye stereograms. |
| [🕶️ STEREOSCOPIC](https://github.com/Amorano/Jovimetrix/wiki/CREATE#%EF%B8%8F-stereoscopic) | Simulates depth perception in images. |
| [📝 TEXT GENERATOR](https://github.com/Amorano/Jovimetrix/wiki/CREATE#-text-generator) | Uses any system font with auto-fit or manual placement. |
| [🎶 WAVE GRAPH](https://github.com/Amorano/Jovimetrix/wiki/CREATE#-wave-graph) | Visualizes audio waveforms as bars. |

## DEVICE

| Node | Description |
|------|-------------|
| [✳️ MIDI FILTER](https://github.com/Amorano/Jovimetrix/wiki/DEVICE#%EF%B8%8F-midi-filter) | Filter MIDI messages by channel, message type or value. |
| [❇️ MIDI FILTER EZ](https://github.com/Amorano/Jovimetrix/wiki/DEVICE#%EF%B8%8F-midi-filter-ez) | Filter MIDI messages by channel, message type or value. |
| [🎛️ MIDI MESSAGE](https://github.com/Amorano/Jovimetrix/wiki/DEVICE#%EF%B8%8F-midi-message) | Expands a MIDI message into its values. |
| [🎹 MIDI READER](https://github.com/Amorano/Jovimetrix/wiki/DEVICE#-midi-reader) | Capture MIDI devices and pass the data into Comfy. |
| [🎥 SPOUT WRITER](https://github.com/Amorano/Jovimetrix/wiki/DEVICE#-spout-writer) | Sends frames to a specified Spout receiver application for real-time video sharing. |
| [📺 STREAM READER](https://github.com/Amorano/Jovimetrix/wiki/DEVICE#-stream-reader) | Connect system media devices and remote streams into ComfyUI workflows. |
| [🎞️ STREAM WRITER](https://github.com/Amorano/Jovimetrix/wiki/DEVICE#%EF%B8%8F-stream-writer) | Broadcast ComfyUI Node outputs to custom webserver endpoint. |

## UTILITY

| Node | Description |
|------|-------------|
| [📓 AKASHIC](https://github.com/Amorano/Jovimetrix/wiki/UTILITY#-akashic) | Display the top-level attributes of an output. |
| [📚 ARRAY](https://github.com/Amorano/Jovimetrix/wiki/UTILITY#-array) | Merging, pickle, slice, random select, or index data. |
| [📽 EXPORT](https://github.com/Amorano/Jovimetrix/wiki/UTILITY#-export) | Take your frames out static or animated (GIF). |
| [📈 GRAPH](https://github.com/Amorano/Jovimetrix/wiki/UTILITY#-graph) | Graphs historical execution run values. |
| [🗃 QUEUE](https://github.com/Amorano/Jovimetrix/wiki/UTILITY#-queue) | Cycle lists of images files or strings for node inputs. |
| [🚌 ROUTE](https://github.com/Amorano/Jovimetrix/wiki/UTILITY#-route) | Pass all data because the default is broken on connection. |
| [💾 SAVE OUTPUT](https://github.com/Amorano/Jovimetrix/wiki/UTILITY#-save-output) | Save output image with metadata to any path. |
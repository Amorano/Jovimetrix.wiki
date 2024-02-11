<b><code>COPY IMAGES INTO COMFYUI TO LOAD SHOWN WORKFLOW</code></b>


[CREATE](https://github.com/Amorano/Jovimetrix/wiki/CREATE#create) | &nbsp;
---|---
[CONSTANT 🟪](https://github.com/Amorano/Jovimetrix/wiki/CREATE#-constant)|Create a single RGBA block of color. Useful for masks, overlays and general filtering.
[SHAPE GENERATOR ✨](https://github.com/Amorano/Jovimetrix/wiki/CREATE#-shape-generator)|Generate polyhedra for masking or texture work.
[TEXT GENERATOR 📝](https://github.com/Amorano/Jovimetrix/wiki/CREATE#-text-generator)|Uses any system font with auto-fit or manual placement.
[STEREOGRAM 📻](https://github.com/Amorano/Jovimetrix/wiki/CREATE#-stereogram)|Make a magic eye stereograms.
[GLSL 🍩](https://github.com/Amorano/Jovimetrix/wiki/CREATE#-glsl)|GLSL Shader support
<img width=150/>|<img width=800/>

[ADJUST](https://github.com/Amorano/Jovimetrix/wiki/ADJUST#adjust) | &nbsp;
---|---
[ADJUST 🕸️](https://github.com/Amorano/Jovimetrix/wiki/ADJUST#%EF%B8%8F-adjust)|Blur, Sharpen, Emboss, Levels, HSV, Edge detection.
[COLOR MATCH 💞](https://github.com/Amorano/Jovimetrix/wiki/ADJUST#-color-match)|Project the colors of one image  onto another or use a pre-defined color target.
[THRESHOLD 📉](https://github.com/Amorano/Jovimetrix/wiki/ADJUST#-threshold)|Clip an input based on a mid point value.
<img width=150/>|<img width=800/>

[COMPOSE](https://github.com/Amorano/Jovimetrix/wiki/COMPOSE) | &nbsp;
---|---
[TRANSFORM 🏝️](https://github.com/Amorano/Jovimetrix/wiki/COMPOSE#-transform)|Translate, Rotate, Scale, Tile, Mirror, Re-project and invert an input.
[BLEND ⚗️](https://github.com/Amorano/Jovimetrix/wiki/COMPOSE#%EF%B8%8F-blend)|Applies selected operation to 2 inputs with optional mask using a linear blend (alpha).
[PIXEL SPLIT 💔](https://github.com/Amorano/Jovimetrix/wiki/COMPOSE#-pixel-split)|Splits images into constituent R, G and B and A channels.
[PIXEL MERGE 🫂](https://github.com/Amorano/Jovimetrix/wiki/COMPOSE#-pixel-merge)|Combine 3 or 4 inputs into a single image
[STACK ➕](https://github.com/Amorano/Jovimetrix/wiki/COMPOSE#-stack)|Union multiple latents horizontal, vertical or in a grid.
[CROP ✂️](https://github.com/Amorano/Jovimetrix/wiki/COMPOSE#%EF%B8%8F-crop)|Clip away sections of an image and backfill with optional color matte.
[COLOR THEORY 🛞](https://github.com/Amorano/Jovimetrix/wiki/COMPOSE#-color-theory)|Generate Complimentary, Triadic and Tetradic color sets.
<img width=150/>|<img width=800/>

[IMAGE](https://github.com/Amorano/Jovimetrix/wiki/IMAGE) | &nbsp;
---|---
[EXPORT 📽](https://github.com/Amorano/Jovimetrix/wiki/IMAGE#-export)|Take your frames out static or animated (GIF)
[IMAGE DIFF 📏](https://github.com/Amorano/Jovimetrix/wiki/IMAGE#-image_diff)|Explicitly show the differences between two images via self-similarity index
<img width=150/>|<img width=800/>

[CALC](https://github.com/Amorano/Jovimetrix/wiki/CALC) | &nbsp;
---|---
[VALUE #️⃣](https://github.com/Amorano/Jovimetrix/wiki/CALC#%EF%B8%8F%E2%83%A3-value)|Create a value for most types; also universal constants.
[CONVERT🧬](https://github.com/Amorano/Jovimetrix/wiki/CALC#-convert)|Convert INT, FLOAT, VEC*, STRING and BOOL.
[CALC OP UNARY 🎲](https://github.com/Amorano/Jovimetrix/wiki/CALC#-calc-op-unary)|Perform a Unary Operation on an input.
[CALC OP BINARY 🌟](https://github.com/Amorano/Jovimetrix/wiki/CALC#-calc-op-binary)|Perform a Binary Operation on two inputs.
[LERP 🔰](https://github.com/Amorano/Jovimetrix/wiki/CALC#-lerp)|Interpolate between two values with or without a smoothing.
<img width=150/>|<img width=800/>

[ANIMATE](https://github.com/Amorano/Jovimetrix/wiki/ANIMATE) | &nbsp;
---|---
[TICK ⏱](https://github.com/Amorano/Jovimetrix/wiki/ANIMATE#-tick)|Periodic pulse exporting normalized, delta since last pulse and count.
[WAVE GENERATOR 🌊](https://github.com/Amorano/Jovimetrix/wiki/ANIMATE#-wave_generator)|Periodic and Non-Periodic Sinosodials.
<img width=150/>|<img width=800/>

[FLOW](https://github.com/Amorano/Jovimetrix/wiki/FLOW) | &nbsp;
---|---
[COMPARISON 🕵🏽](https://github.com/Amorano/Jovimetrix/wiki/FLOW#-comparison)|Compare two inputs: A=B, A!=B, A>B, A>=B, A<B, A<=B
[DELAY ✋🏽](https://github.com/Amorano/Jovimetrix/wiki/FLOW#-delay)|Delay traffic. Electrons on the data bus go round.
[HOLD VALUE 🫴🏽](https://github.com/Amorano/Jovimetrix/wiki/FLOW#-hold-value)|When engaged will send the last value it had even with new values arriving.
[IF-THEN-ELSE 🔀](https://github.com/Amorano/Jovimetrix/wiki/FLOW#-if-then-else)|IF <valid> then A else B
<img width=150/>|<img width=800/>

[DEVICE](https://github.com/Amorano/Jovimetrix/wiki/DEVICE) | &nbsp;
---|---
[MIDI READER🎹](https://github.com/Amorano/Jovimetrix/wiki/DEVICE#-midi-reader)|Capture MIDI devices and pass the data into Comfy.
[MIDI MESSAGE🎛️](https://github.com/Amorano/Jovimetrix/wiki/DEVICE#%EF%B8%8F-midi-message)|Expands a MIDI message into its values.
[MIDI FILTER ✳️](https://github.com/Amorano/Jovimetrix/wiki/DEVICE#%EF%B8%8F-midi-filter)|Filter MIDI messages by channel, message type or value.
[MIDI FILTER EZ ❇️](https://github.com/Amorano/Jovimetrix/wiki/DEVICE#%EF%B8%8F-midi-filter-ez)|Filter MIDI messages by channel, message type or value.
[STREAM READER📺](https://github.com/Amorano/Jovimetrix/wiki/DEVICE#-stream-reader)|Connect system media devices and remote streams into ComfyUI workflows.
[STREAM WRITER🎞️](https://github.com/Amorano/Jovimetrix/wiki/DEVICE#%EF%B8%8F-stream-writer)|Broadcast ComfyUI Node outputs to custom webserver endpoint.
<img width=150/>|<img width=800/>

[AUDIO](https://github.com/Amorano/Jovimetrix/wiki/AUDIO) | &nbsp;
---|---
[GRAPH WAVE▶ ılıılı](https://github.com/Amorano/Jovimetrix/wiki/AUDIO#-graph-wave)|Import and display audio linear waveform data.
<img width=150/>|<img width=800/>

[UTILITY](https://github.com/Amorano/Jovimetrix/wiki/UTILITY) | &nbsp;
---|---
[VALUE GRAPH📈](https://github.com/Amorano/Jovimetrix/wiki/UTILITY#-value-graph)|Graphs historical execution run values
[AKASHIC📓](https://github.com/Amorano/Jovimetrix/wiki/UTILITY#-akashic)|Display the top level attributes of an output
[QUEUE🗃](https://github.com/Amorano/Jovimetrix/wiki/UTILITY#-queue)|Cycle lists of images files or strings for node inputs.
[SELECT🤏🏽](https://github.com/Amorano/Jovimetrix/wiki/UTILITY#-select)|Select an item from a user explicit list of inputs.
[RE-ROUTE🚌](https://github.com/Amorano/Jovimetrix/wiki/UTILITY#-re-route)|Pass all data because the default is broken on connection
<img width=150/>|<img width=800/>

[GLSL](https://github.com/Amorano/Jovimetrix/wiki/GLSL) | &nbsp;
---|---
[GLSL - GRAYSCALE](https://github.com/Amorano/Jovimetrix/wiki/GLSL#-glsl-grayscale)|Converts input to grayscale.
[GLSL - NOISE](https://github.com/Amorano/Jovimetrix/wiki/GLSL#-glsl-noise)|Various noise functions
[GLSL - PATTERN](https://github.com/Amorano/Jovimetrix/wiki/GLSL#-glsl-pattern)|Pattern factory wip.
[GLSL - POLYGON](https://github.com/Amorano/Jovimetrix/wiki/GLSL#-glsl-polygon)|Make convex polygons
[GLSL - MAP](https://github.com/Amorano/Jovimetrix/wiki/GLSL#-glsl-map)|Re-project an image
[GLSL - SELECT RANGE](https://github.com/Amorano/Jovimetrix/wiki/GLSL#-glsl-select-range)|Select a value range from an image for masking.
[GLSL - MIRROR](https://github.com/Amorano/Jovimetrix/wiki/GLSL#-glsl-mirror)|Mirror an input with an optional custom pivot.
[GLSL - ROTATE](https://github.com/Amorano/Jovimetrix/wiki/GLSL#-glsl-rotate)|Rotate an input.
[GLSL - TILER](https://github.com/Amorano/Jovimetrix/wiki/GLSL#-glsl-tiler)|A tiling utility wip.
[GLSL - VFX](https://github.com/Amorano/Jovimetrix/wiki/GLSL#-glsl-vfx)|Various Video Effects.
<img width=150/>|<img width=800/>

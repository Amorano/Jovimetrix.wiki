
# NODE REFERENCE

<img
    style="display: block; margin-left: auto; margin-right: auto; width: 99%;"
    src="https://github.com/Amorano/Jovimetrix-examples/blob/master/node/overview_nodes.png"
    alt="GENERAL NODE OVERVIEW">
</img>

<b><code>COPY IMAGES INTO COMFYUI TO LOAD SHOWN WORKFLOW</code></b>

## CREATE
Make shapes, images and masks

### 🟪 CONSTANT
Set a single RGB value. Useful for masks, overlays and general filtering

[![🟪 CONSTANT](https://github.com/Amorano/Jovimetrix-examples/blob/master/node/node_constant.png "When you need a block of color")](https://github.com/Amorano/Jovimetrix-examples/blob/master/node/node_constant.png)

<img style="display: block; width: 256px;"
  src="https://github.com/Amorano/Jovimetrix-examples/blob/master/node/simple/node_constant-simple.png"
  alt="constant color node for when you need a block of color"/>

### ✨ SHAPE GENERATOR
Generate polyhedra for masking or texture work

![✨ SHAPE GENERATOR](https://github.com/Amorano/Jovimetrix-examples/blob/master/node/node_shape_generator.png "Generate images and masks in various polygonal shapes")

<img style="display: block; width: 256px;"
  src="https://github.com/Amorano/Jovimetrix-examples/blob/master/node/simple/node_shape_generator-simple.png"
  alt="Generate images and masks in various polygonal shapes"/>

### 📻 STEREOGRAM
Make a magic eye stereograms.

![📻 STEREOGRAM](https://github.com/Amorano/Jovimetrix-examples/blob/master/node/node_stereogram.png "Make a magic eye stereograms")

<img style="display: block; width: 256px;"
  src="https://github.com/Amorano/Jovimetrix-examples/blob/master/node/simple/node_stereogram-simple.png"
  alt="Make a magic eye stereograms" />

### 🍩 GLSL
GLSL Shader support

![🍩 GLSL](https://github.com/Amorano/Jovimetrix-examples/blob/master/node/node_glsl.png "GLSL Shader support")

<img style="display: block; width: 256px;"
  src="https://github.com/Amorano/Jovimetrix-examples/blob/master/node/simple/node_glsl-simple.png"
  alt="GLSL Shader support" />

## ADJUST
Manipulate pixels with effects

### 🕸️ ADJUST
Blur, Sharpen and Emboss an input

![🕸️ ADJUST](https://github.com/Amorano/Jovimetrix-examples/blob/master/node/node_adjust.png "Blur, Sharpen and Emboss an input")

<img style="display: block; width: 256px;"
  src="https://github.com/Amorano/Jovimetrix-examples/blob/master/node/simple/node_adjust-simple.png"
  alt="Blur, Sharpen and Emboss an input" />

### 💞 COLOR MATCH
Color match based on a B input or template color maps

![💞 COLOR MATCH](https://github.com/Amorano/Jovimetrix-examples/blob/master/node/node_color_match.png "Color match based on a B input or template color maps")

<img style="display: block; width: 256px;"
  src="https://github.com/Amorano/Jovimetrix-examples/blob/master/node/simple/node_color_match-simple.png" alt="Color match based on a B input or template color maps"> />

### 📉 THRESHOLD
Clip an input based on a mid point value

![📉 THRESHOLD](https://github.com/Amorano/Jovimetrix-examples/blob/master/node/node_threshold.png "Clip an input based on a mid point value")

<img style="display: block; width: 256px;"
  src="https://github.com/Amorano/Jovimetrix-examples/blob/master/node/simple/node_adjust-threshold-simple.png"
  alt="Clip an input based on a mid point value" />

## COMPOSE
Arrange visual elements within a frame to create balance, harmony, and interest

### 🌱 TRANSFORM
Translate, Rotate, and Scale an input. Options allow for CROP or WRAPing of the edges

![🌱 TRANSFORM](https://github.com/Amorano/Jovimetrix-examples/blob/master/node/node_transform.png "Translate, Rotate, and Scale an input. Options allow for CROP or WRAPing of the edges")

<img style="display: block; width: 256px;"
  src="https://github.com/Amorano/Jovimetrix-examples/blob/master/node/simple/node_transform-simple.png"
  alt="Translate, Rotate, and Scale an input. Options allow for CROP or WRAPing of the edges" />

### ⚗️ BLEND
Compose 2 inputs together with optional alpha mask along a linear blend

![⚗️ BLEND](https://github.com/Amorano/Jovimetrix-examples/blob/master/node/node_blend.png "Compose 2 inputs together an alpha mask and linear blend scalar")

<img style="display: block; width: 256px;"
  src="https://github.com/Amorano/Jovimetrix-examples/blob/master/node/simple/node_blend-simple.png"
  alt="Compose 2 inputs together an alpha mask and linear blend scalar" />

### 💔 PIXEL SPLIT
Splits pixel blocks into it's constituent R, G and B channels

![💔 PIXEL SPLIT](https://github.com/Amorano/Jovimetrix-examples/blob/master/node/node_pixel_split.png "Splits pixel blocks into it's constituent R, G and B channels")

<img style="display: block; width: 256px;"
  src="https://github.com/Amorano/Jovimetrix-examples/blob/master/node/simple/node_pixel_split-simple.png"
  alt="Splits pixel blocks into it's constituent R, G and B channels" />

### 🫱🏿‍🫲🏼 PIXEL MERGE
Combines multiple inputs into a single block of pixels

![🫱🏿‍🫲🏼 Pixel Merge](https://github.com/Amorano/Jovimetrix-examples/blob/master/node/node_pixel_merge.png "Combines multiple inputs into a single block of pixels")

<img style="display: block; width: 256px;"
  src="https://github.com/Amorano/Jovimetrix-examples/blob/master/node/simple/node_pixel_merge-simple.png"
  alt="Combines multiple inputs into a single block of pixels" />

### ➕ MERGE
Combine two inputs into a new image, side by side, top-down or in a grid

![➕ MERGE](https://github.com/Amorano/Jovimetrix-examples/blob/master/node/node_merge.png "Combine two inputs into a new image, side by side, top-down or in a grid")

<img style="display: block; width: 256px;"
  src="https://github.com/Amorano/Jovimetrix-examples/blob/master/node/simple/node_merge-simple.png"
  alt="Combine two inputs into a new image, side by side, top-down or in a grid" />

### ✂️ CROP
Clip away sections of an image and back-fill the matte

![✂️ CROP](https://github.com/Amorano/Jovimetrix-examples/blob/master/node/comp/crop/node_comp-crop.png "Clip away sections of an image and back-fill the matte")

<img style="display: block; width: 256px;"
  src="https://github.com/Amorano/Jovimetrix-examples/blob/master/node/simple/node_crop-simple.png"
  alt="Clip away sections of an image and backfill the matte" />

### 🛞 COLOR THEORY
Generate Complimentary, Triadic and Tetradic color sets

![🛞 COLOR THEORY](https://github.com/Amorano/Jovimetrix-examples/blob/master/node/node_color_theory.png "Generate Complimentary, Triadic and Tetradic color sets")

<img style="display: block; width: 256px;"
  src="https://github.com/Amorano/Jovimetrix-examples/blob/master/node/simple/node_color_theory-simple.png"
  alt="Generate Complimentary, Triadic and Tetradic color sets" />

## IMAGE
Image manipulation

### 📽 EXPORT
Take your frames out static or animated (GIF)

![📽 EXPORT](https://github.com/Amorano/Jovimetrix-examples/blob/master/node/node_color_theory.png "Take your frames out static or animated (GIF)")

<img style="display: block; width: 256px;"
  src="https://github.com/Amorano/Jovimetrix-examples/blob/master/node/simple/node_color_theory-simple.png"
  alt="Take your frames out static or animated (GIF)" />

### 📏 IMAGE DIFF
Explicitly show the differences between two images

![📏 IMAGE DIFF](https://github.com/Amorano/Jovimetrix-examples/blob/master/node/node_image_diff.png "Explicitly show the differences between two images")

<img style="display: block; width: 256px;"
  src="https://github.com/Amorano/Jovimetrix-examples/blob/master/node/simple/node_image_diff-simple.png"
  alt="Explicitly show the differences between two images" />

## CALC
Convert or perform mathematical operations on value types.

### #️⃣ VALUE
Create a value for most types; also universal constants

![#️⃣ VALUE](https://github.com/Amorano/Jovimetrix-examples/blob/master/node/node_value.png "Create a value for most types; also universal constants")

<img style="display: block; width: 256px;"
  src="https://github.com/Amorano/Jovimetrix-examples/blob/master/node/simple/node_value-simple.png"
  alt="Create a value for most types; also universal constants" />

### 🧬 CONVERT
Convert INT, FLOAT, VEC*, STRING and BOOL

![🧬 CONVERT](https://github.com/Amorano/Jovimetrix-examples/blob/master/node/node_convert.png "Convert INT, FLOAT, VEC*, STRING and BOOL")

<img style="display: block; width: 256px;"
  src="https://github.com/Amorano/Jovimetrix-examples/blob/master/node/simple/node_convert-simple.png"
  alt="Convert INT, FLOAT, VEC*, STRING and BOOL" />

### 🎲 CALC OP UNARY
Perform a Unary Operation on an input

![🎲 CALC OP UNARY](https://github.com/Amorano/Jovimetrix-examples/blob/master/node/node_calc_op_unary.png "Perform a Unary Operation on an input")

<img style="display: block; width: 256px;"
  src="https://github.com/Amorano/Jovimetrix-examples/blob/master/node/simple/node_calc_op_unary-simple.png"
  alt="Perform a Unary Operation on an input" />

### 🌟 CALC OP BINARY
Perform a Binary Operation on two inputs

![🌟 CALC OP BINARY](https://github.com/Amorano/Jovimetrix-examples/blob/master/node/node_calc_op_binary.png "Perform a Binary Operation on two inputs")

<img style="display: block; width: 256px;"
  src="https://github.com/Amorano/Jovimetrix-examples/blob/master/node/simple/node_calc_op_binary-simple.png"
  alt="Perform a Binary Operation on two inputs" />

### 🔰 LERP
Interpolate between two values with or without a smoothing

![🔰 LERP](https://github.com/Amorano/Jovimetrix-examples/blob/master/node/node_lerp.png "Interpolate between two values with or without a smoothing")

<img style="display: block; width: 256px;"
  src="https://github.com/Amorano/Jovimetrix-examples/blob/master/node/simple/node_lerp-simple.png"
  alt="Interpolate between two values with or without a smoothing" />

## ANIMATE
Make things move with (a)periodic procedural motion

### 🕛 TICK
Periodic pulse exporting normalized, delta since last pulse and count

![🕛 TICK](https://github.com/Amorano/Jovimetrix-examples/blob/master/node/node_tick.png "Periodic pulse exporting normalized, delta since last pulse and count")

<img style="display: block; width: 256px;"
  src="https://github.com/Amorano/Jovimetrix-examples/blob/master/node/simple/node_tick-simple.png"
  alt="Periodic pulse exporting normalized, delta since last pulse and count" />

### 🌊 WAVE GENERATOR
Periodic and Non-Periodic Sinosodials

![🌊 WAVE GENERATOR](https://github.com/Amorano/Jovimetrix-examples/blob/master/node/node_wave_generator.png "Periodic and Non-Periodic Sinosodials")

<img style="display: block; width: 256px;"
  src="https://github.com/Amorano/Jovimetrix-examples/blob/master/node/simple/node_wave_generator-simple.png"
  alt="Periodic and Non-Periodic Sinosodials" />

## FLOW
Control the way ComfyUI routes and uses nodes when calculating

### 🕵🏽 COMPARISON
A=B, A!=B, A&gt;B, A>=B, A&lt;B, A<=B

![🕵🏽 COMPARISON](https://github.com/Amorano/Jovimetrix-examples/blob/master/node/node_comparison.png "A=B, A!=B, A&gt;B, A>=B, A&lt;B, A<=B")

<img style="display: block; width: 256px;"
  src="https://github.com/Amorano/Jovimetrix-examples/blob/master/node/simple/node_comparison-simple.png"
  alt="A=B, A!=B, A&gt;B, A>=B, A&lt;B, A<=B" />

### ✋ DELAY
Pause or hold outputs

![✋ DELAY](https://github.com/Amorano/Jovimetrix-examples/blob/master/node/node_delay.png "Pause or hold outputs")

<img style="display: block; width: 256px;"
  src="https://github.com/Amorano/Jovimetrix-examples/blob/master/node/simple/node_delay-simple.png"
  alt="Pause or hold outputs" />

### HOLD
When engaged will send the last value it had even with new values arriving.

![🫴🏽 HOLD](https://github.com/Amorano/Jovimetrix-examples/blob/master/node/node_hold.png "When engaged will send the last value it had even with new values arriving.")

<img style="display: block; width: 256px;"
  src="https://github.com/Amorano/Jovimetrix-examples/blob/master/node/simple/node_hold-simple.png"
  alt="When engaged will send the last value it had even with new values arriving." />

### SELECT
Select an item from a user explicit list of inputs.

![🤏🏽 SELECT](https://github.com/Amorano/Jovimetrix-examples/blob/master/node/node_select.png "Select an item from a user explicit list of inputs.")

<img style="display: block; width: 256px;"
  src="https://github.com/Amorano/Jovimetrix-examples/blob/master/node/simple/node_select-simple.png"
  alt="Select an item from a user explicit list of inputs." />

## DEVICE
Load images from system cameras, monitors and URL resources.

### 🎹 MIDI READER
Capture a MIDI port and pass controls through to Comfy

![🎹 MIDI READER](https://github.com/Amorano/Jovimetrix-examples/blob/master/node/node_midi_reader.png "Capture a MIDI port and pass controls through to Comfy")

<img style="display: block; width: 256px;"
  src="https://github.com/Amorano/Jovimetrix-examples/blob/master/node/simple/node_midi_reader-simple.png"
  alt="Capture a MIDI port and pass controls through to Comfy" />

### 🎛️ MIDI MESSAGE
Expands a MIDI message into its values

![🎛️ MIDI MESSAGE](https://github.com/Amorano/Jovimetrix-examples/blob/master/node/node_midi_message.png "Expands a MIDI message into its values")

<img style="display: block; width: 256px;"
  src="https://github.com/Amorano/Jovimetrix-examples/blob/master/node/simple/node_midi_message-simple.png"
  alt="Expands a MIDI message into its values" />

### 🎹 MIDI FILTER
Filter MIDI messages by channel, message type or value

![🎹 MIDI FILTER](https://github.com/Amorano/Jovimetrix-examples/blob/master/node/node_mini_filter.png "Filter MIDI messages by channel, message type or value")

<img style="display: block; width: 256px;"
  src="https://github.com/Amorano/Jovimetrix-examples/blob/master/node/simple/node_midi_filter-simple.png"
  alt="Filter MIDI messages by channel, message type or value" />

### 🎹 MIDI FILTER EZ
Filter MIDI messages by channel, message type or value

![🎹 MIDI FILTER EZ](https://github.com/Amorano/Jovimetrix-examples/blob/master/node/node_midi_filter_ez.png "Filter MIDI messages by channel, message type or value")

<img style="display: block; width: 256px;"
  src="https://github.com/Amorano/Jovimetrix-examples/blob/master/node/simple/node_midi_filter_ez-simple.png"
  alt="Filter MIDI messages by channel, message type or value" />

### 📺 STREAM READER
Connect system media devices and remote streams into ComfyUI workflows

![📺 STREAM READER](https://github.com/Amorano/Jovimetrix-examples/blob/master/node/node_stream_reader.png "Connect system media devices and remote streams into ComfyUI workflows")

<img style="display: block; width: 256px;"
  src="https://github.com/Amorano/Jovimetrix-examples/blob/master/node/node_stream_reader-simple.png"
  alt="Simple webcam capture setup" />

<img style="display: block; width: 256px;"
  src="https://github.com/Amorano/Jovimetrix-examples/blob/master/node/node_stream_reader-mask.png"
  alt="Webcam with a simple shape mask for realtime overlay" />

<img style="display: block; width: 256px;"
  src="https://github.com/Amorano/Jovimetrix-examples/blob/master/node/node_stream_reader-multiple.png"
  alt="Complex filtering with webcams" />

### 🎞️ STREAM WRITER
Broadcast ComfyUI Node outputs to custom webserver endpoint

![🎞️ STREAM WRITER](https://github.com/Amorano/Jovimetrix-examples/blob/master/node/node_stream_writer.png "Broadcast ComfyUI Node outputs to custom webserver endpoint")

<img style="display: block; width: 256px;"
  src="https://github.com/Amorano/Jovimetrix-examples/blob/master/node/simple/node_stream_writer-simple.png"
  alt="Broadcast ComfyUI Node outputs to custom webserver endpoint" />

## AUDIO

### 🎶 GRAPH WAVE
Export an audio file as a linear waveform along with the linear wave data

![🎶 GRAPH WAVE](https://github.com/Amorano/Jovimetrix-examples/blob/master/node/node_graph_wave.png "Export an audio file as a linear waveform along with the linear wave data")

<img style="display: block; width: 256px;"
  src="https://github.com/Amorano/Jovimetrix-examples/blob/master/node/simple/node_graph_wave-simple.png"
  alt="Generate Complimentary, Triadic and Tetradic color sets" />

## UTILITY

### 🗃 QUEUE
Cycle lists of images files or strings for node inputs

![🗃 QUEUE](https://github.com/Amorano/Jovimetrix-examples/blob/master/node/node_queue.png "Cycle lists of images files or strings for node inputs")
<img style="display: block; width: 256px;"
  src="https://github.com/Amorano/Jovimetrix-examples/blob/master/node/simple/node_queue-simple.png"
  alt="Cycle lists of images files or strings for node inputs" />

### 📓 AKASHIC
Display the top level attributes of an output

![📓 AKASHIC](https://github.com/Amorano/Jovimetrix-examples/blob/master/node/node_akashic.png "Display the top level attributes of an output")
<img style="display: block; width: 256px;"
  src="https://github.com/Amorano/Jovimetrix-examples/blob/master/node/simple/node_akashic-simple.png"
  alt="Display the top level attributes of an output" />

### 📈 VALUE GRAPH
Graphs historical execution run values

![📈 VALUE GRAPH](https://github.com/Amorano/Jovimetrix-examples/blob/master/node/node_value_graph.png "Graphs historical execution run values")
<img style="display: block; width: 256px;"
  src="https://github.com/Amorano/Jovimetrix-examples/blob/master/node/simple/node_value_graph-simple.png"
  alt="Graphs historical execution run values" />

### 🚌 RE-ROUTE
Pass all data because the default is broken on connection

![🚌 RE-ROUTE](https://github.com/Amorano/Jovimetrix-examples/blob/master/node/node_re-route.png "Pass all data because the default is broken on connection")
<img style="display: block; width: 256px;"
  src="https://github.com/Amorano/Jovimetrix-examples/blob/master/node/simple/node_re-route-simple.png"
  alt="Pass all data because the default is broken on connection" />

## GLSL

### GRAYSCALE
Converts input to grayscale

![GLSL - GRAYSCALE](https://github.com/Amorano/Jovimetrix-examples/blob/master/glsl/glsl-grayscale.png)

<img style="display: block; width: 256px;"
  src="https://github.com/Amorano/Jovimetrix-examples/blob/master/glsl/glsl-grayscale-simple.png"
  alt="" />

### NOISE
Various noise functions

![GLSL - NOISE](https://github.com/Amorano/Jovimetrix-examples/blob/master/glsl/glsl-noise.png)

<img style="display: block; width: 256px;"
  src="https://github.com/Amorano/Jovimetrix-examples/blob/master/glsl/glsl-noise-simple.png"
  alt="" />

### PATTERN
Pattern factory wip.

![GLSL - PATTERN](https://github.com/Amorano/Jovimetrix-examples/blob/master/glsl/glsl-pattern.png)

<img style="display: block; width: 256px;"
  src="https://github.com/Amorano/Jovimetrix-examples/blob/master/glsl/glsl-pattern-simple.png"
  alt="" />

### POLYGON
Make convex polygons

![GLSL - POLYGON](https://github.com/Amorano/Jovimetrix-examples/blob/master/glsl/glsl-polygon.png)

<img style="display: block; width: 256px;"
  src="https://github.com/Amorano/Jovimetrix-examples/blob/master/glsl/glsl-polygon-simple.png"
  alt="" />

### MAP
Re-project an image

![GLSL - MAP](https://github.com/Amorano/Jovimetrix-examples/blob/master/glsl/glsl-map.png)

<img style="display: block; width: 256px;"
  src="https://github.com/Amorano/Jovimetrix-examples/blob/master/glsl/glsl-map-simple.png"
  alt="" />

### SELECT RANGE
Select a value range from an image for masking.

![GLSL - SELECT RANGE](https://github.com/Amorano/Jovimetrix-examples/blob/master/glsl/glsl-select_range.png)

<img style="display: block; width: 256px;"
  src="https://github.com/Amorano/Jovimetrix-examples/blob/master/glsl/glsl-select_range-simple.png"
  alt="" />

### MIRROR
Mirror an input with an optional custom pivot.

![GLSL - MIRROR](https://github.com/Amorano/Jovimetrix-examples/blob/master/glsl/glsl-mirror.png)

<img style="display: block; width: 256px;"
  src="https://github.com/Amorano/Jovimetrix-examples/blob/master/glsl/glsl-mirror-simple.png"
  alt="" />

### ROTATE
Rotate an input.

![GLSL - ROTATE](https://github.com/Amorano/Jovimetrix-examples/blob/master/glsl/glsl-rotate.png)

<img style="display: block; width: 256px;"
  src="https://github.com/Amorano/Jovimetrix-examples/blob/master/glsl/glsl-rotate-simple.png"
  alt="" />

### TILER
A tiling utility wip.

![GLSL - TILER](https://github.com/Amorano/Jovimetrix-examples/blob/master/glsl/glsl-tiler.png)

<img style="display: block; width: 256px;"
  src="https://github.com/Amorano/Jovimetrix-examples/blob/master/glsl/glsl-tiler-simple.png"
  alt="" />

### VFX
Various Video Effects.

![GLSL - VFX](https://github.com/Amorano/Jovimetrix-examples/blob/master/glsl/glsl-vfx.png)

<img style="display: block; width: 256px;"
  src="https://github.com/Amorano/Jovimetrix-examples/blob/master/glsl/glsl-vfx-simple.png"
  alt="" />

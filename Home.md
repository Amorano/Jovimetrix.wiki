
# NODE REFERENCE

<img
    style="display: block; margin-left: auto; margin-right: auto; width: 100%;"
    src="https://github.com/Amorano/Jovimetrix-examples/blob/master/node/overview.png"
    alt="GENERAL NODE OVERVIEW">
</img>

<b><code>COPY</code> [EXAMPLE IMAGES](https://github.com/Amorano/Jovimetrix-examples/blob/master/node) <code>INTO COMFYUI TO LOAD SHOWN WORKFLOW</code></b>

## CREATE

### 🟪 CONSTANT

Set a single RGB value. Useful for masks, overlays and general filtering

![🟪 CONSTANT](https://github.com/Amorano/Jovimetrix-examples/blob/master/node/node_constant.png "When you need a block of color")

<img style="display: block; margin-left: auto; margin-right: auto; width: 25%;"
  src="https://github.com/Amorano/Jovimetrix-examples/blob/master/node/simple/node_constant-simple.png"
  alt="constant color node for when you need a block of color"/>

### ✨ SHAPE GENERATOR

Generate polyhedra for masking or texture work

![✨ SHAPE GENERATOR](https://github.com/Amorano/Jovimetrix-examples/blob/master/node/node_shape_generator.png "Generate images and masks in various polygonal shapes")

<img style="display: block; margin-left: auto; margin-right: auto; width: 100%;"
  src="https://github.com/Amorano/Jovimetrix-examples/blob/master/node/simple/node_shape_generator-simple.png" 
  alt="Generate images and masks in various polygonal shapes"/>

### 🍩 GLSL

GLSL Shader support

![🍩 GLSL](https://github.com/Amorano/Jovimetrix-examples/blob/master/node/node_glsl.png "GLSL Shader support")

<img style="display: block; margin-left: auto; margin-right: auto; width: 100%;"
  src="https://github.com/Amorano/Jovimetrix-examples/blob/master/node/simple/node_glsl-simple.png" 
  alt="GLSL Shader support" />

## ADJUST

### 🕸️ ADJUST

Blur, Sharpen and Emboss an input

![🕸️ ADJUST](https://github.com/Amorano/Jovimetrix-examples/blob/master/node/node_adjust.png "Blur, Sharpen and Emboss an input")

<img style="display: block; margin-left: auto; margin-right: auto; width: 100%;" 
  src="https://github.com/Amorano/Jovimetrix-examples/blob/master/node/simple/node_adjust-simple.png" 
  alt="Blur, Sharpen and Emboss an input" />

### 💞 COLOR MATCH

Color match based on a B input or template color maps

![💞 COLOR MATCH](https://github.com/Amorano/Jovimetrix-examples/blob/master/node/node_color_match.png "Color match based on a B input or template color maps")

<img style="display: block; margin-left: auto; margin-right: auto; width: 100%;"
  src="https://github.com/Amorano/Jovimetrix-examples/blob/master/node/simple/node_color_match-simple.png" alt="Color match based on a B input or template color maps"> />

### 📉 THRESHOLD

Clip an input based on a mid point value

![📉 THRESHOLD](https://github.com/Amorano/Jovimetrix-examples/blob/master/node/node_threshold.png "Clip an input based on a mid point value")

<img style="display: block; margin-left: auto; margin-right: auto; width: 100%;" 
  src="https://github.com/Amorano/Jovimetrix-examples/blob/master/node/simple/node_adjust-threshold-simple.png"
  alt="Clip an input based on a mid point value" />

## COMPOSE

### 🌱 TRANSFORM
Translate, Rotate, and Scale an input. Options allow for CROP or WRAPing of the edges

![🌱 TRANSFORM](https://github.com/Amorano/Jovimetrix-examples/blob/master/node/node_transform.png "Translate, Rotate, and Scale an input. Options allow for CROP or WRAPing of the edges")

<img style="display: block; margin-left: auto; margin-right: auto; width: 100%;" 
  src="https://github.com/Amorano/Jovimetrix-examples/blob/master/node/simple/node_transform-simple.png" 
  alt="Translate, Rotate, and Scale an input. Options allow for CROP or WRAPing of the edges" \>

### ⚗️ BLEND
Compose 2 inputs together with optional alpha mask along a linear blend

![⚗️ BLEND](https://github.com/Amorano/Jovimetrix-examples/blob/master/node/node_blend.png "Compose 2 inputs together an alpha mask and linear blend scalar")

<img style="display: block; margin-left: auto; margin-right: auto; width: 100%;" 
  src="https://github.com/Amorano/Jovimetrix-examples/blob/master/node/simple/node_blend-simple.png" 
  alt="Compose 2 inputs together an alpha mask and linear blend scalar" \>

### 💔 PIXEL SPLIT
Splits pixel blocks into it's constituent R, G and B channels

![💔 PIXEL SPLIT](https://github.com/Amorano/Jovimetrix-examples/blob/master/node/node_pixel_split.png "Splits pixel blocks into it's constituent R, G and B channels")

<img style="display: block; margin-left: auto; margin-right: auto; width: 100%;" 
  src="https://github.com/Amorano/Jovimetrix-examples/blob/master/node/simple/node_pixel_split-simple.png" 
  alt="Splits pixel blocks into it's constituent R, G and B channels" \>

### 🫱🏿‍🫲🏼 PIXEL MERGE
Combines multiple inputs into a single block of pixels

![🫱🏿‍🫲🏼 Pixel Merge](https://github.com/Amorano/Jovimetrix-examples/blob/master/node/node_pixel_merge.png "Combines multiple inputs into a single block of pixels")

<img style="display: block; margin-left: auto; margin-right: auto; width: 100%;" 
  src="https://github.com/Amorano/Jovimetrix-examples/blob/master/node/simple/node_pixel_merge-simple.png" 
  alt="Combines multiple inputs into a single block of pixels" \>

### ➕ MERGE
Combine two inputs into a new image, side by side, top-down or in a grid

![➕ MERGE](https://github.com/Amorano/Jovimetrix-examples/blob/master/node/node_merge.png "Combine two inputs into a new image, side by side, top-down or in a grid")

<img style="display: block; margin-left: auto; margin-right: auto; width: 100%;" 
  src="https://github.com/Amorano/Jovimetrix-examples/blob/master/node/simple/node_merge-simple.png" 
  alt="Combine two inputs into a new image, side by side, top-down or in a grid" \>

### ✂️ CROP
Clip away sections of an image and back-fill the matte

![✂️ CROP](https://github.com/Amorano/Jovimetrix-examples/blob/master/node/comp/crop/node_comp-crop.png "Clip away sections of an image and back-fill the matte")

<img style="display: block; margin-left: auto; margin-right: auto; width: 100%;" 
  src="https://github.com/Amorano/Jovimetrix-examples/blob/master/node/simple/node_crop-simple.png" 
  alt="Clip away sections of an image and backfill the matte" \>

### 🛞 COLOR THEORY
Generate Complimentary, Triadic and Tetradic color sets

![🛞 COLOR THEORY](https://github.com/Amorano/Jovimetrix-examples/blob/master/node/node_color_theory.png "Generate Complimentary, Triadic and Tetradic color sets")

<img style="display: block; margin-left: auto; margin-right: auto; width: 100%;" 
  src="https://github.com/Amorano/Jovimetrix-examples/blob/master/node/simple/node_color_theory-simple.png" 
  alt="Generate Complimentary, Triadic and Tetradic color sets" \>

## IMAGE
Image manipulation

### 🛞 EXPORT
Generate Complimentary, Triadic and Tetradic color sets

![🛞 EXPORT](https://github.com/Amorano/Jovimetrix-examples/blob/master/node/node_color_theory.png "Generate Complimentary, Triadic and Tetradic color sets")

<img style="display: block; margin-left: auto; margin-right: auto; width: 100%;" 
  src="https://github.com/Amorano/Jovimetrix-examples/blob/master/node/simple/node_color_theory-simple.png" 
  alt="Generate Complimentary, Triadic and Tetradic color sets" \>

### 🛞 IMAGE DIFF
Generate Complimentary, Triadic and Tetradic color sets

![🛞 IMAGE DIFF](https://github.com/Amorano/Jovimetrix-examples/blob/master/node/node_color_theory.png "Generate Complimentary, Triadic and Tetradic color sets")

<img style="display: block; margin-left: auto; margin-right: auto; width: 100%;" 
  src="https://github.com/Amorano/Jovimetrix-examples/blob/master/node/simple/node_color_theory-simple.png" 
  alt="Generate Complimentary, Triadic and Tetradic color sets" \>

## CALC


### 🛞 VALUE
Generate Complimentary, Triadic and Tetradic color sets

![🛞 EXPORT](https://github.com/Amorano/Jovimetrix-examples/blob/master/node/node_color_theory.png "Generate Complimentary, Triadic and Tetradic color sets")

<img style="display: block; margin-left: auto; margin-right: auto; width: 100%;" 
  src="https://github.com/Amorano/Jovimetrix-examples/blob/master/node/simple/node_color_theory-simple.png" 
  alt="Generate Complimentary, Triadic and Tetradic color sets" \>

### 🛞 CONVERT
Generate Complimentary, Triadic and Tetradic color sets

![🛞 IMAGE DIFF](https://github.com/Amorano/Jovimetrix-examples/blob/master/node/node_color_theory.png "Generate Complimentary, Triadic and Tetradic color sets")

<img style="display: block; margin-left: auto; margin-right: auto; width: 100%;" 
  src="https://github.com/Amorano/Jovimetrix-examples/blob/master/node/simple/node_color_theory-simple.png" 
  alt="Generate Complimentary, Triadic and Tetradic color sets" \>

### 🛞 CALC OP UNARY
Generate Complimentary, Triadic and Tetradic color sets

![🛞 EXPORT](https://github.com/Amorano/Jovimetrix-examples/blob/master/node/node_color_theory.png "Generate Complimentary, Triadic and Tetradic color sets")

<img style="display: block; margin-left: auto; margin-right: auto; width: 100%;" 
  src="https://github.com/Amorano/Jovimetrix-examples/blob/master/node/simple/node_color_theory-simple.png" 
  alt="Generate Complimentary, Triadic and Tetradic color sets" \>

### 🛞 CALC OP BINARY
Generate Complimentary, Triadic and Tetradic color sets

![🛞 IMAGE DIFF](https://github.com/Amorano/Jovimetrix-examples/blob/master/node/node_color_theory.png "Generate Complimentary, Triadic and Tetradic color sets")

<img style="display: block; margin-left: auto; margin-right: auto; width: 100%;" 
  src="https://github.com/Amorano/Jovimetrix-examples/blob/master/node/simple/node_color_theory-simple.png" 
  alt="Generate Complimentary, Triadic and Tetradic color sets" \>

### 🛞 LERP
Generate Complimentary, Triadic and Tetradic color sets

![🛞 IMAGE DIFF](https://github.com/Amorano/Jovimetrix-examples/blob/master/node/node_color_theory.png "Generate Complimentary, Triadic and Tetradic color sets")

<img style="display: block; margin-left: auto; margin-right: auto; width: 100%;" 
  src="https://github.com/Amorano/Jovimetrix-examples/blob/master/node/simple/node_color_theory-simple.png" 
  alt="Generate Complimentary, Triadic and Tetradic color sets" \>

## ANIMATE

### 🕛 TICK
Periodic pulse exporting normalized, delta since last pulse and count

![🕛 TICK](https://github.com/Amorano/Jovimetrix-examples/blob/master/node/node_tick.png "Periodic pulse exporting normalized, delta since last pulse and count")

### 🌊 WAVE GENERATOR
Periodic and Non-Periodic Sinosodials

![🌊 WAVE GENERATOR](https://github.com/Amorano/Jovimetrix-examples/blob/master/node/node_wave_generator.png "Periodic and Non-Periodic Sinosodials")

## FLOW
Control the way ComfyUI routes and uses nodes when calculating

### 🕵🏽 COMPARISON
A=B, A!=B, A&gt;B, A>=B, A&lt;B, A<=B

![🕵🏽 COMPARISON](https://github.com/Amorano/Jovimetrix-examples/blob/master/node/node_comparison.png "A=B, A!=B, A&gt;B, A>=B, A&lt;B, A<=B")

### ✋ DELAY
Pause or hold outputs

![✋ DELAY](https://github.com/Amorano/Jovimetrix-examples/blob/master/node/node_delay.png "Pause or hold outputs")

### HOLD
IF A THEN B ELSE C

![🔀 IF-THEN-ELSE](https://github.com/Amorano/Jovimetrix-examples/blob/master/node/flow/if-then-else/node_flow-if-then-else.png "IF A THEN B ELSE C")

### SELECT
IF A THEN B ELSE C

![🔀 IF-THEN-ELSE](https://github.com/Amorano/Jovimetrix-examples/blob/master/node/flow/if-then-else/node_flow-if-then-else.png "IF A THEN B ELSE C")

## DEVICE
Load images from system cameras, monitors and URL resources.

### 🎹 MIDI READER
Capture a MIDI port and pass controls through to Comfy

![🎹 MIDI READER](https://github.com/Amorano/Jovimetrix-examples/blob/master/node/device/midi_reader/node_device-midi_reader.png "Capture a MIDI port and pass controls through to Comfy")

### 🎹 MIDI MESSAGE
Capture a MIDI port and pass controls through to Comfy

![🎹 MIDI MESSAGE](https://github.com/Amorano/Jovimetrix-examples/blob/master/node/device/midi_reader/node_device-midi_reader.png "Capture a MIDI port and pass controls through to Comfy")

### 🎹 MIDI FILTER
Capture a MIDI port and pass controls through to Comfy

![🎹 MIDI FILTER](https://github.com/Amorano/Jovimetrix-examples/blob/master/node/device/midi_reader/node_device-midi_reader.png "Capture a MIDI port and pass controls through to Comfy")

### 🎹 MIDI FILTER EZ
Capture a MIDI port and pass controls through to Comfy

![🎹 MIDI FILTER EZ](https://github.com/Amorano/Jovimetrix-examples/blob/master/node/device/midi_reader/node_device-midi_reader.png "Capture a MIDI port and pass controls through to Comfy")

### 📺 STREAM READER
Connect system media directly into ComfyUI workflows

![📺 STREAM READER](https://github.com/Amorano/Jovimetrix-examples/blob/master/node/device/stream_reader/node_device-stream_reader.png "Connect system media directly into ComfyUI workflows")

<img style="display: block; margin-left: auto; margin-right: auto; width: 100%;"
  src="https://github.com/Amorano/Jovimetrix-examples/blob/master/node/device/stream_reader/node_device-stream_reader-simple.png"
  alt="Simple webcam capture setup" />
<img style="display: block; margin-left: auto; margin-right: auto; width: 100%;"
  src="https://github.com/Amorano/Jovimetrix-examples/blob/master/node/device/stream_reader/node_device-stream_reader-mask.png"
  alt="Webcam with a simple shape mask for realtime overlay" />
<img style="display: block; margin-left: auto; margin-right: auto; width: 100%;"
  src="https://github.com/Amorano/Jovimetrix-examples/blob/master/node/device/stream_reader/node_device-stream_reader-multiple.png"
  alt="Complex filtering with webcams" />

### 🎞️ STREAM WRITER
Broadcast ComfyUI Node outputs to custom web server endpoint

![🎞️ STREAM WRITER](https://github.com/Amorano/Jovimetrix-examples/blob/master/node/device/stream_writer/node_device-stream_writer.png "Broadcast ComfyUI Node outputs to custom web server endpoint")

## AUDIO

### 🎶 GRAPH WAVE
Export an audio file as a linear waveform along with the linear wave data

![🎶 GRAPH WAVE](https://github.com/Amorano/Jovimetrix-examples/blob/master/node/node_graph_wave.png "Export an audio file as a linear waveform along with the linear wave data")

## UTILITY

### ⚙️ QUEUE
Change Jovimetrix Global Options
![⚙️ QUEUE](https://github.com/Amorano/Jovimetrix-examples/blob/master/node/util/options/node_util-options.png "Change Jovimetrix Global Options")

### ⚙️ AKASHIC
Change Jovimetrix Global Options
![⚙️ AKASHIC](https://github.com/Amorano/Jovimetrix-examples/blob/master/node/util/options/node_util-options.png "Change Jovimetrix Global Options")

### ⚙️ VALUE GRAPH
Change Jovimetrix Global Options
![⚙️ VALUE GRAPH](https://github.com/Amorano/Jovimetrix-examples/blob/master/node/util/options/node_util-options.png "Change Jovimetrix Global Options")

### ⚙️ RE-ROUTE
Change Jovimetrix Global Options
![⚙️ RE-ROUTE](https://github.com/Amorano/Jovimetrix-examples/blob/master/node/util/options/node_util-options.png "Change Jovimetrix Global Options")

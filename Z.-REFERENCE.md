# CALC

These nodes enable a wide range of mathematical operations and conversions on various value types. They offer capabilities for comparisons, delays, interpolations, unary and binary operations, component swapping, timing control, value generation, and waveform creation. This set of tools is essential for performing complex calculations, synchronizing workflows, and generating dynamic data for various applications.

## 🕵🏽 COMPARISON
Evaluates two inputs (A and B) with a specified comparison operators and optional values for successful and failed comparisons. The node performs the specified operation element-wise between corresponding elements of A and B. If the comparison is successful for all elements, it returns the success value; otherwise, it returns the failure value. The node supports various comparison operators such as EQUAL, GREATER_THAN, LESS_THAN, AND, OR, IS, IN, etc.

![🕵🏽 COMPARISON](https://github.com/Amorano/Jovimetrix-examples/blob/master/node/COMPARISON/COMPARISON.png "Evaluates two inputs (A and B) with a specified comparison operators and optional values for successful and failed comparisons.")

## ✋ DELAY
Introduce pauses in the workflow that accept an optional input to pass through and a timer parameter to specify the duration of the delay. If no timer is provided, it defaults to a maximum delay. During the delay, it periodically checks for messages to interrupt the delay. Once the delay is completed, it returns the input passed to it.

![✋ DELAY](https://github.com/Amorano/Jovimetrix-examples/blob/master/node/DELAY/DELAY.png "Introduce pauses in the workflow that accept an optional input to pass through and a timer parameter to specify the duration of the delay.")

## 🔰 LERP
Calculate linear interpolation between two values or vectors based on a blending factor (alpha). The node accepts optional start (IN_A) and end (IN_B) points, a blending factor (FLOAT), and various input types for both start and end points, such as single values (X, Y), 2-value vectors (IN_A2, IN_B2), 3-value vectors (IN_A3, IN_B3), and 4-value vectors (IN_A4, IN_B4). Additionally, you can specify the easing function (EASE) and the desired output type (TYPE). It supports various easing functions for smoother transitions.

![🔰 LERP](https://raw.githubusercontent.com/Amorano/Jovimetrix-examples/master/node/LERP/LERP.png "Calculate linear interpolation between two values or vectors based on a blending factor (alpha).")

## 🎲 OP UNARY
Perform single function operations like absolute value, mean, median, mode, magnitude, normalization, maximum, or minimum on input values.

![🎲 OP UNARY](https://raw.githubusercontent.com/Amorano/Jovimetrix-examples/master/node/OP%20UNARY/OP%20UNARY.png "Perform single function operations like absolute value, mean, median, mode, magnitude, normalization, maximum, or minimum on input values.")

## 🌟 OP BINARY
Execute binary operations like addition, subtraction, multiplication, division, and bitwise operations on input values, supporting various data types and vector sizes.

![🌟 OP BINARY](https://raw.githubusercontent.com/Amorano/Jovimetrix-examples/master/node/OP%20BINARY/OP%20BINARY.png "Execute binary operations like addition, subtraction, multiplication, division, and bitwise operations on input values, supporting various data types and vector sizes.")

## 😵 SWIZZLE
Swap components between two vectors based on specified swizzle patterns and values. It provides flexibility in rearranging vector elements dynamically.

![😵 SWIZZLE](https://raw.githubusercontent.com/Amorano/Jovimetrix-examples/master/node/SWIZZLE/SWIZZLE.png "Swap components between two vectors based on specified swizzle patterns and values. It provides flexibility in rearranging vector elements dynamically.")

## 🕛 TICK
A timer and frame counter, emitting pulses or signals based on time intervals. It allows precise synchronization and control over animation sequences, with options to adjust FPS, BPM, and loop points. This node is useful for generating time-based events or driving animations with rhythmic precision.

![🕛 TICK](https://github.com/Amorano/Jovimetrix-examples/blob/master/node/TICK/TICK.png "A timer and frame counter, emitting pulses or signals based on time intervals.")

## 🧬 VALUE
Supplies raw or default values for various data types, supporting vector input with components for X, Y, Z, and W. It also provides a string input option.

![🧬 VALUE](https://raw.githubusercontent.com/Amorano/Jovimetrix-examples/master/node/VALUE/VALUE.png "Supplies raw or default values for various data types, supporting vector input with components for X, Y, Z, and W.")

## 🌊 WAVE GENERATOR
Produce waveforms like sine, square, or sawtooth with adjustable frequency, amplitude, phase, and offset. It's handy for creating oscillating patterns or controlling animation dynamics. This node emits both continuous floating-point values and integer representations of the generated waves.

![🌊 WAVE GENERATOR](https://github.com/Amorano/Jovimetrix-examples/blob/master/node/WAVE%20GEN/WAVE%20GEN.png "Produce waveforms like sine, square, or sawtooth with adjustable frequency, amplitude, phase, and offset.")

# COMPOSE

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

# CREATE

| Node | Description |
|------|-------------|
| [🟪 CONSTANT](https://github.com/Amorano/Jovimetrix/wiki/CREATE#-constant) | Create a single RGBA block of color. Useful for masks, overlays, and general filtering. |
| [🍩 GLSL](https://github.com/Amorano/Jovimetrix/wiki/CREATE#-glsl) | GLSL Shader support. |
| [✨SHAPE GENERATOR](https://github.com/Amorano/Jovimetrix/wiki/CREATE#-shape-generator) | Generate polyhedrons for masking or texture work. |
| [📻 STEREOGRAM](https://github.com/Amorano/Jovimetrix/wiki/CREATE#-stereogram) | Generates false perception 3D images from 2D input aka magic eye stereograms. |
| [🕶️ STEREOSCOPIC](https://github.com/Amorano/Jovimetrix/wiki/CREATE#%EF%B8%8F-stereoscopic) | Simulates depth perception in images. |
| [📝 TEXT GENERATOR](https://github.com/Amorano/Jovimetrix/wiki/CREATE#-text-generator) | Uses any system font with auto-fit or manual placement. |
| [🎶 WAVE GRAPH](https://github.com/Amorano/Jovimetrix/wiki/CREATE#-wave-graph) | Visualizes audio waveforms as bars. |

# DEVICE

| Node | Description |
|------|-------------|
| [✳️ MIDI FILTER](https://github.com/Amorano/Jovimetrix/wiki/DEVICE#%EF%B8%8F-midi-filter) | Filter MIDI messages by channel, message type or value. |
| [❇️ MIDI FILTER EZ](https://github.com/Amorano/Jovimetrix/wiki/DEVICE#%EF%B8%8F-midi-filter-ez) | Filter MIDI messages by channel, message type or value. |
| [🎛️ MIDI MESSAGE](https://github.com/Amorano/Jovimetrix/wiki/DEVICE#%EF%B8%8F-midi-message) | Expands a MIDI message into its values. |
| [🎹 MIDI READER](https://github.com/Amorano/Jovimetrix/wiki/DEVICE#-midi-reader) | Capture MIDI devices and pass the data into Comfy. |
| [🎥 SPOUT WRITER](https://github.com/Amorano/Jovimetrix/wiki/DEVICE#-spout-writer) | Sends frames to a specified Spout receiver application for real-time video sharing. |
| [📺 STREAM READER](https://github.com/Amorano/Jovimetrix/wiki/DEVICE#-stream-reader) | Connect system media devices and remote streams into ComfyUI workflows. |
| [🎞️ STREAM WRITER](https://github.com/Amorano/Jovimetrix/wiki/DEVICE#%EF%B8%8F-stream-writer) | Broadcast ComfyUI Node outputs to custom webserver endpoint. |

# UTILITY

| Node | Description |
|------|-------------|
| [📓 AKASHIC](https://github.com/Amorano/Jovimetrix/wiki/UTILITY#-akashic) | Display the top-level attributes of an output. |
| [📚 ARRAY](https://github.com/Amorano/Jovimetrix/wiki/UTILITY#-array) | Merging, pickle, slice, random select, or index data. |
| [📽 EXPORT](https://github.com/Amorano/Jovimetrix/wiki/UTILITY#-export) | Take your frames out static or animated (GIF). |
| [📈 GRAPH](https://github.com/Amorano/Jovimetrix/wiki/UTILITY#-graph) | Graphs historical execution run values. |
| [🗃 QUEUE](https://github.com/Amorano/Jovimetrix/wiki/UTILITY#-queue) | Cycle lists of images files or strings for node inputs. |
| [🚌 ROUTE](https://github.com/Amorano/Jovimetrix/wiki/UTILITY#-route) | Pass all data because the default is broken on connection. |
| [💾 SAVE OUTPUT](https://github.com/Amorano/Jovimetrix/wiki/UTILITY#-save-output) | Save output image with metadata to any path. |
These nodes provide advanced capabilities for arranging and manipulating visual elements within a frame, allowing for the creation of balanced and harmonious compositions. They enable precise pixel manipulation with various effects, including blending, color adjustments, filtering, and transformations. This suite of tools ensures creative control and flexibility in your image processing workflows.

# 🕸️ ADJUST
Enhance and modify images with various effects such as blurring, sharpening, color tweaks, and edge detection. Customize parameters like radius, value, and contrast, and use masks for selective effects. Advanced options include pixelation, quantization, and morphological operations like dilation and erosion. Handle transparency effortlessly to ensure seamless blending of effects. This node is ideal for simple adjustments and complex image transformations.

![🕸️ ADJUST](https://raw.githubusercontent.com/Amorano/Jovimetrix-examples/master/node/ADJUST/ADJUST.png "Enhance and modify images with various effects such as blurring, sharpening, color tweaks, and edge detection.")

# ⚗️ BLEND
Combine two input images using various blending modes, such as normal, screen, multiply, overlay, etc. It also supports alpha blending and masking to achieve complex compositing effects. This node is essential for creating layered compositions and adding visual richness to images.

![⚗️ BLEND](https://github.com/Amorano/Jovimetrix-examples/blob/master/node/BLEND/BLEND.png "Combine two input images using various blending modes, such as normal, screen, multiply, overlay, etc.")

# 👁‍🗨 COLOR BLIND
Simulate color blindness effects on images. You can select various types of color deficiencies, adjust the severity of the effect, and apply the simulation using different simulators. This node is ideal for accessibility testing and design adjustments, ensuring inclusivity in your visual content.

![👁‍🗨 COLORBLIND](https://raw.githubusercontent.com/Amorano/Jovimetrix-examples/master/node/COLOR%20BLIND/COLOR%20BLIND.png "Simulate color blindness effects on images.")

# 💞 COLOR MATCH
Adjust the color scheme of one image to match another with the Color Match Node. Choose from various color matching modes, including LUT, Histogram, and Reinhard. You can specify options like color maps, the number of colors, and whether to flip or invert the images. This node allows for the creation of seamless and cohesive visuals, making it ideal for texture work or masking in motion graphics and design projects.

![💞 COLOR MATCH](https://raw.githubusercontent.com/Amorano/Jovimetrix-examples/master/node/COLOR%20MATCH/COLOR%20MATCH.png "Adjust the color scheme of one image to match another with the Color Match Node.")

# 🛞 COLOR THEORY
Apply various color harmony schemes to an input image using the Color Theory Node, generating multiple color variants based on the selected scheme. Supported schemes include complimentary, analogous, triadic, tetradic, and more. Users can customize the angle of separation for color calculations, offering flexibility in color manipulation and exploration of different color palettes.

![🛞 COLOR THEORY](https://github.com/Amorano/Jovimetrix-examples/blob/master/node/COLOR%20THEORY/COLOR%20THEORY.png "Apply various color harmony schemes to an input image using the Color Theory Node, generating multiple color variants based on the selected scheme. ")

# ✂️ CROP
Extract a portion of an input image or resize it. It supports various cropping modes, including center cropping, custom XY cropping, and free-form polygonal cropping. This node is useful for preparing image data for specific tasks or extracting regions of interest.

![✂️ CROP](https://github.com/Amorano/Jovimetrix-examples/blob/master/node/CROP/CROP.png "Extract a portion of an input image or resize it.")

# 🤿 FILTER MASK
The Filter Mask node allows you to create masks based on color ranges within an image, ideal for selective filtering and masking tasks. You can specify the color range using start and end values along with an optional fuzziness factor to adjust the range. This node provides flexibility in defining precise color-based masks for various image processing applications.

![🤿 FILTER MASK](https://raw.githubusercontent.com/Amorano/Jovimetrix-examples/master/node/FILTER%20MASK/FILTER%20MASK.png "Create masks based on color ranges within an image")

# ⬇️ FLATTEN
Combine multiple input images into a single image by summing their pixel values. This operation is useful for merging multiple layers or images into one composite image, such as combining different elements of a design or merging masks. Users can specify the blending mode and interpolation method to control how the images are combined. Additionally, a matte can be applied to adjust the transparency of the final composite image.

![⬇️ FLATTEN](https://github.com/Amorano/Jovimetrix-examples/blob/master/node/FLATTEN/FLATTEN.png "Combine multiple input images into a single image by summing their pixel values.")

# 🇲🇺 GRADIENT MAP
Remaps an input image using a gradient lookup table (LUT) to allow precise control over color mapping by applying the gradient to the input image. The gradient image will be translated into a single row lookup table. This node is useful for artistic effects, color grading, and mapping specific color ranges to achieve desired visual effects.

![🇲🇺 GRADIENT MAP](https://github.com/Amorano/Jovimetrix-examples/blob/master/node/GRADIENT%20MAP/GRADIENT%20MAP.png "Remaps an input image using a gradient lookup table (LUT) to allow precise control over color mapping by applying the gradient to the input image.")

# 🫱🏿‍🫲🏼 PIXEL MERGE
Combines individual color channels (red, green, blue) along with an optional mask channel to create a composite image. This node is useful for merging separate color components into a single image for visualization or further processing.

![🫱🏿‍🫲🏼 Pixel Merge](https://github.com/Amorano/Jovimetrix-examples/blob/master/node/PIXEL%20MERGE/PIXEL%20MERGE.png "Combines individual color channels (red, green, blue) along with an optional mask channel to create a composite image.")

# 💔 PIXEL SPLIT
Takes an input image and splits it into its individual color channels (red, green, blue), along with a mask channel. This node is useful for separating different color components of an image for further processing or analysis.

![💔 PIXEL SPLIT](https://github.com/Amorano/Jovimetrix-examples/blob/master/node/PIXEL%20SPLIT/PIXEL%20SPLIT.png "Takes an input image and splits it into its individual color channels (red, green, blue), along with a mask channel.")

# 🔃 PIXEL SWAP
Swap pixel values between two input images based on specified channel swizzle operations. Options include pixel inputs, swap operations for red, green, blue, and alpha channels, and constant values for each channel. The swap operations allow for flexible pixel manipulation by determining the source of each channel in the output image, whether it be from the first image, the second image, or a constant value.

![🔃 Pixel Swap](https://github.com/Amorano/Jovimetrix-examples/blob/master/node/PIXEL%20SWAP/PIXEL%20SWAP.png "Swap pixel values between two input images based on specified channel swizzle operations.")

# ➕ STACK
Merge multiple input images into a single composite image by stacking them along a specified axis. Options include axis, stride, scaling mode, width and height, interpolation method, and matte color. The axis parameter allows for horizontal, vertical, or grid stacking of images, while stride controls the spacing between them.

![➕ STACK](https://github.com/Amorano/Jovimetrix-examples/blob/master/node/STACK/STACK.png "Merge multiple input images into a single composite image by stacking them along a specified axis.")

# 📉 THRESHOLD
Define a range and apply it to an image for segmentation and feature extraction. Choose from various threshold modes, such as binary and adaptive, and adjust the threshold value and block size to suit your needs. You can also invert the resulting mask if necessary. This node is versatile for a variety of image processing tasks.

![📉 THRESHOLD](https://raw.githubusercontent.com/Amorano/Jovimetrix-examples/master/node/THRESHOLD/THRESHOLD.png "Define a range and apply it to an image for segmentation and feature extraction.")

# 🌱 TRANSFORM
Apply various geometric transformations to images, including translation, rotation, scaling, mirroring, tiling and perspective projection. It offers extensive control over image manipulation to achieve desired visual effects.

![🌱 TRANSFORM](https://github.com/Amorano/Jovimetrix-examples/blob/master/node/TRANSFORM/TRANSFORM.png "Apply various geometric transformations to images, including translation, rotation, scaling, mirroring, tiling and perspective projection.")
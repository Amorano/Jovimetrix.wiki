# 📓 AKASHIC
Visualize data. It accepts various types of data, including images, text, and other types. If no input is provided, it returns an empty result. The output consists of a dictionary containing UI-related information, such as base64-encoded images and text representations of the input data.

![📓 AKASHIC](https://github.com/Amorano/Jovimetrix-examples/blob/master/node/akashic/akashic.png "Display the top level attributes of an output")
<img style="display: block; width: 256px;"
  src="https://github.com/Amorano/Jovimetrix-examples/blob/master/node/akashic/akashic-simple.png"
  alt="Display the top level attributes of an output" />

# 📚 ARRAY
Processes a batch of data based on the selected mode, such as merging, picking, slicing, random selection, or indexing. Allows for flipping the order of processed items and dividing the data into chunks.

![📚 ARRAY](https://github.com/Amorano/Jovimetrix-examples/blob/master/node/array/array.png "Processes a batch of data based on the selected mode, such as merging, picking, slicing, random selection, or indexing.")
<img style="display: block; width: 256px;"
  src="https://github.com/Amorano/Jovimetrix-examples/blob/master/node/array/array-simple.png"
  alt="Display the top level attributes of an output" />

# 📽 EXPORT
Responsible for saving images or animations to disk. It supports various output formats such as GIF and GIFSKI. Users can specify the output directory, filename prefix, image quality, frame rate, and other parameters. Additionally, it allows overwriting existing files or generating unique filenames to avoid conflicts. The node outputs the saved images or animation as a tensor.

![📽 EXPORT](https://github.com/Amorano/Jovimetrix-examples/blob/master/node/export/export.png "Responsible for saving images or animations to disk.")
<img style="display: block; width: 256px;"
  src="https://github.com/Amorano/Jovimetrix-examples/blob/master/node/export/export-simple.png"
  alt="Display the top level attributes of an output" />

# 📈 GRAPH
Visualize a series of data points over time. It accepts a dynamic number of values to graph and display, with options to reset the graph or specify the number of values. The output is an image displaying the graph, allowing users to analyze trends and patterns.

![📈 GRAPH](https://github.com/Amorano/Jovimetrix-examples/blob/master/node/graph/graph.png "Visualize a series of data points over time")
<img style="display: block; width: 256px;"
  src="https://github.com/Amorano/Jovimetrix-examples/blob/master/node/graph/graph-simple.png"
  alt="Visualize a series of data points over time" />

# 🗃 QUEUE
Manage a queue of items, such as file paths or data. It supports various formats including images, videos, text files, and JSON files. Users can specify the current index for the queue item, enable pausing the queue, or reset it back to the first index. The node outputs the current item in the queue, the entire queue, the current index, and the total number of items in the queue.

![🗃 QUEUE](https://github.com/Amorano/Jovimetrix-examples/blob/master/node/queue/queue.png "Manage a queue of items, such as file paths or data.")
<img style="display: block; width: 256px;"
  src="https://github.com/Amorano/Jovimetrix-examples/blob/master/node/queue/queue-simple.png"
  alt="Manage a queue of items, such as file paths or data" />

# 🚌 ROUTE
Routes the input data from the optional input ports to the output port, preserving the order of inputs. The `PASS_IN` optional input is directly passed through to the output, while other optional inputs are collected and returned as tuples, preserving the order of insertion.

![🚌 ROUTE](https://github.com/Amorano/Jovimetrix-examples/blob/master/node/route/route.png "Routes the input data from the optional input ports to the output port, preserving the order of inputs.")
<img style="display: block; width: 256px;"
  src="https://github.com/Amorano/Jovimetrix-examples/blob/master/node/route/route-simple.png"
  alt="Routes the input data from the optional input ports to the output port, preserving the order of inputs." />

# 💾 SAVE OUTPUT
Save the output image along with its metadata to the specified path. Supports saving additional user metadata and prompt information.

![💾 SAVE OUTPUT](https://github.com/Amorano/Jovimetrix-examples/blob/master/node/SAVE%20OUTPUT/SAVE%20OUTPUT.png "Save the output image along with its metadata to the specified path.")
<img style="display: block; width: 256px;"
  src="https://github.com/Amorano/Jovimetrix-examples/blob/master/node/SAVE%20OUTPUT/SAVE%20OUTPUT.png-simple.png"
  alt="Save the output image along with its metadata to the specified path." />


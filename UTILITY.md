These nodes enable comprehensive data visualization, processing, and management. They support various operations such as visualizing data, processing arrays, exporting media, graphing data points, managing queues, routing data, and saving output with metadata. This suite of tools ensures efficient handling and analysis of multimedia and data-driven projects.

# 📓 AKASHIC
Visualize data. It accepts various types of data, including images, text, and other types. If no input is provided, it returns an empty result. The output consists of a dictionary containing UI-related information, such as base64-encoded images and text representations of the input data.

![📓 AKASHIC](https://github.com/Amorano/Jovimetrix-examples/blob/master/node/AKASHIC/AKASHIC.png "Visualize data.")

# 📚 ARRAY
Processes a batch of data based on the selected mode, such as merging, picking, slicing, random selection, or indexing. Allows for flipping the order of processed items and dividing the data into chunks.

![📚 ARRAY](https://github.com/Amorano/Jovimetrix-examples/blob/master/node/ARRAY/ARRAY.png "Processes a batch of data based on the selected mode, such as merging, picking, slicing, random selection, or indexing.")

# 📽 EXPORT
Responsible for saving images or animations to disk. It supports various output formats such as GIF and GIFSKI. Users can specify the output directory, filename prefix, image quality, frame rate, and other parameters. Additionally, it allows overwriting existing files or generating unique filenames to avoid conflicts. The node outputs the saved images or animation as a tensor.

![📽 EXPORT](https://github.com/Amorano/Jovimetrix-examples/blob/master/node/EXPORT/EXPORT.png "Responsible for saving images or animations to disk.")

# 📈 GRAPH
Visualize a series of data points over time. It accepts a dynamic number of values to graph and display, with options to reset the graph or specify the number of values. The output is an image displaying the graph, allowing users to analyze trends and patterns.

![📈 GRAPH](https://github.com/Amorano/Jovimetrix-examples/blob/master/node/GRAPH/GRAPH.png "Visualize a series of data points over time")

# 🗃 QUEUE
Manage a queue of items, such as file paths or data. It supports various formats including images, videos, text files, and JSON files. Users can specify the current index for the queue item, enable pausing the queue, or reset it back to the first index. The node outputs the current item in the queue, the entire queue, the current index, and the total number of items in the queue.

![🗃 QUEUE](https://github.com/Amorano/Jovimetrix-examples/blob/master/node/QUEUE/QUEUE.png "Manage a queue of items, such as file paths or data.")

# 🚌 ROUTE
Routes the input data from the optional input ports to the output port, preserving the order of inputs. The `PASS_IN` optional input is directly passed through to the output, while other optional inputs are collected and returned as tuples, preserving the order of insertion.

![🚌 ROUTE](https://github.com/Amorano/Jovimetrix-examples/blob/master/node/ROUTE/ROUTE.png "Routes the input data from the optional input ports to the output port, preserving the order of inputs.")

# 💾 SAVE OUTPUT
Save the output image along with its metadata to the specified path. Supports saving additional user metadata and prompt information.

![💾 SAVE OUTPUT](https://github.com/Amorano/Jovimetrix-examples/blob/master/node/SAVE%20OUTPUT/SAVE%20OUTPUT.png "Save the output image along with its metadata to the specified path.")
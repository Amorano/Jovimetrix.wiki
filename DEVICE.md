These nodes facilitate the loading and processing of multimedia data from various sources, including system cameras, monitors, and URL resources. They provide robust tools for capturing, filtering, and streaming MIDI and video data. This ensures comprehensive control and flexibility for integrating multimedia elements into your projects.

# 🎹 MIDI READER
Captures MIDI messages from an external MIDI device or controller. It monitors MIDI input and provides information about the received MIDI messages, including whether a note is being played, the MIDI channel, control number, note number, value, and a normalized value. This node is essential for integrating MIDI control into various applications, such as music production, live performances, and interactive installations.

![🎹 MIDI READER](https://raw.githubusercontent.com/Amorano/Jovimetrix-examples/master/node/MIDI%20READER/MIDI%20READER.png "Captures MIDI messages from an external MIDI device or controller.")

# 🎛️ MIDI MESSAGE
Processes MIDI messages received from an external MIDI controller or device. It accepts MIDI messages as input and returns various attributes of the MIDI message, including whether the message is valid, the MIDI channel, control number, note number, value, and normalized value. This node is useful for integrating MIDI control into creative projects, allowing users to respond to MIDI input in real-time.

![🎛️ MIDI MESSAGE](https://raw.githubusercontent.com/Amorano/Jovimetrix-examples/master/node/MIDI%20MESSAGE/MIDI%20MESSAGE.png "Processes MIDI messages received from an external MIDI controller or device.")

# ✳️ MIDI FILTER
Provides advanced filtering capabilities for MIDI messages based on various criteria, including MIDI mode (such as note on or note off), MIDI channel, control number, note number, value, and normalized value. It allows you to filter out unwanted MIDI events and selectively process only the desired ones. This node offers flexibility in MIDI data processing, enabling precise control over which MIDI messages are passed through for further processing.

![✳️ MIDI FILTER](https://raw.githubusercontent.com/Amorano/Jovimetrix-examples/master/node/MIDI%20FILTER/MIDI%20FILTER.png "Provides advanced filtering capabilities for MIDI messages based on various criteria, including MIDI mode (such as note on or note off), MIDI channel, control number, note number, value, and normalized value.")

# ❇️ MIDI FILTER EZ
Filter MIDI messages based on various criteria, including MIDI mode (such as note on or note off), MIDI channel, control number, note number, value, and normalized value. This node is useful for processing MIDI input and selectively passing through only the desired messages. It helps simplify MIDI data handling by allowing you to focus on specific types of MIDI events.


![❇️ MIDI FILTER EZ](https://raw.githubusercontent.com/Amorano/Jovimetrix-examples/master/node/MIDI%20FILTER%20EZ/MIDI%20FILTER%20EZ.png "Filter MIDI messages based on various criteria, including MIDI mode (such as note on or note off), MIDI channel, control number, note number, value, and normalized value.")

# 🎥 SPOUT WRITER
Sends frames to a specified Spout receiver application for real-time video sharing that support Spout. It accepts tensors representing images and allows configuration of parameters such as the Spout host, frame rate, resolution, scaling mode, interpolation method, and matte color. The node continuously streams frames to the specified Spout host, enabling real-time visualization or integration with other applications that support Spout.

![🎥 SPOUT WRITER](https://raw.githubusercontent.com/Amorano/Jovimetrix-examples/master/node/SPOUT%20WRITER/SPOUT%20WRITER.png "Sends frames to a specified Spout receiver application for real-time video sharing that support Spout.")

# 📺 STREAM READER
Capture frames from various sources such as URLs, cameras, monitors, windows, or Spout streams. It supports batch processing, allowing multiple frames to be captured simultaneously. The node provides options for configuring the source, resolution, frame rate, zoom, orientation, and interpolation method. Additionally, it supports capturing frames from multiple monitors or windows simultaneously. The captured frames are returned as tensors, enabling further processing downstream.

![📺 STREAM READER](https://raw.githubusercontent.com/Amorano/Jovimetrix-examples/master/node/STREAM%20READER/STREAM%20READER.png "Capture frames from various sources such as URLs, cameras, monitors, windows, or Spout streams.")

# 🎞️ STREAM WRITER
Sends frames to a specified route, typically for live streaming or recording purposes. It accepts tensors representing images and allows configuration of parameters such as route, resolution, scaling mode, interpolation method, and matte color. The node continuously streams frames to the specified route, enabling real-time visualization or recording of processed video data.

![🎞️ STREAM WRITER](https://raw.githubusercontent.com/Amorano/Jovimetrix-examples/master/node/STREAM%20WRITER/STREAM%20WRITER.png "Sends frames to a specified route, typically for live streaming or recording purposes.")
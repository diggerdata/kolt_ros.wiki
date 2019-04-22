### yolo_server

The YOLO server is a ROS service that takes in an image and produces a detection message.


#### Subscribed Topics

* **`/temperature`** ([sensor_msgs/Temperature])

	The temperature measurements from which the average is computed.


#### Published Topics

* **`/humididty`** ([sensor_msgs/Humidity])

	The humididty measurements from which the average is computed.

#### Parameters

* **`subscriber_topic`** (string, default: "/temperature")

	The name of the input topic.

* **`cache_size`** (int, default: 200, min: 0, max: 1000)

	The size of the cache.
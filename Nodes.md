## yolo_detect

The YOLO server is a ROS service that takes in an image and produces a detection message.


### Request

* **`image`** ([sensor_msgs/Image])

	The temperature measurements from which the average is computed.


### Response

* **`detection`** ([vision_msgs/Detection2DArray])

	The humididty measurements from which the average is computed.

### Parameters

* **`n_gpu`** (int, default: 1)

	Sets the number of GPUs to use to make the prediction. These must be available to the system.

* **`backend`** (string, default: "full_yolo")

	The backend network structure to use. Available types include:
    -  `tiny_yolo`
    -  `squeeze_net`
    -  `mobile_net`
    -  `full_yolo`
    -  `inception3`

    For a full description of each backend see [backends](Backends).

## yolo_predict

The YOLO server is a ROS service that takes in an image and produces a detection message.


### Subscribed Topics

* **`/temperature`** ([sensor_msgs/Temperature])

	The temperature measurements from which the average is computed.


### Published Topics

* **`/humididty`** ([sensor_msgs/Humidity])

	The humididty measurements from which the average is computed.

### Parameters

* **`subscriber_topic`** (string, default: "/temperature")

	The name of the input topic.

* **`cache_size`** (int, default: 200, min: 0, max: 1000)

	The size of the cache.

## vision_pose

The YOLO server is a ROS service that takes in an image and produces a detection message.


### Subscribed Topics

* **`/temperature`** ([sensor_msgs/Temperature])

	The temperature measurements from which the average is computed.


### Published Topics

* **`/humididty`** ([sensor_msgs/Humidity])

	The humididty measurements from which the average is computed.

### Parameters

* **`subscriber_topic`** (string, default: "/temperature")

	The name of the input topic.

* **`cache_size`** (int, default: 200, min: 0, max: 1000)

	The size of the cache.
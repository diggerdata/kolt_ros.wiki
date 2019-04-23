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

* **`input_size`** (int, default: 416)

	The input size of the image to the neural network (`input_size`, `input_size`). This value needs to match the value when training the network.

* **`labels`** (rosparam, default: ["trafficcone"])

	An array of objects to detect. There can be fewer objects in this list than the network was trained on. For example, if the network was trained on the COCO dataset with 80 object categories we might only want to detect `["person"]`.

* **`max_number_detections`** (int, default: 10)

	The max number of detections the network will find per image. Just as with the `labels` this can be shorter than what the network was trained on. If it is shorter, the detections with the top `n` scores will be published.

* **`anchors`** (rosparam, default: [0.57273, 0.677385, 1.87446, 2.06253, 3.33843, 5.47434, 7.88282, 3.52778, 9.77052, 9.16828])

	An array of anchor box values. After doing some clustering studies on ground truth labels, it turns out that most bounding boxes have certain height-width ratios. So instead of directly predicting a bounding box YOLOv2 predicts off-sets from a predetermined set of boxes with particular height and width ratios. These predetermined set of boxes are anchor boxes. This needs to match the value used when training the network. It is *highly* recommended that this parameter not be changed from the default value.

* **`weights_path`** (string, default: $(find kolt)/weights)

	The folder to find the weights files. This includes backend weights and pretrained weights.

* **`weight_file`** (string, default: N/A)

	The pretrained weight file (without a `/`) within the specified `weights_path`.

## yolo_predict

The `yolo_predict` node subscribes to an image topic and sends each off to the `yolo_detect` service to have YOLOv2 run on them. This was setup this way in order to allow for the use of multiple cameras with one YOLO detector. Therefore, there is a copy of this node for each camera.

![Thing](images/detection_server.png)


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
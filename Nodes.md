## yolo_detect

The YOLO server is a ROS service that takes in an image and produces a detection message.


### Request

* **`image`** ([sensor_msgs/Image])

	The input image to run YOLOv2 over.


### Response

* **`detection`** ([vision_msgs/Detection2DArray])

	A detection message with a Detection for each detected bounding box.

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

* **`/camera/depth_registered/image_raw`** ([sensor_msgs/Image])

	The temperature measurements from which the average is computed.
	
* **`/camera/rgb/image_raw`** ([sensor_msgs/Image])

	The temperature measurements from which the average is computed.


### Published Topics

* **`/yolo_predict/detected`** ([vision_msgs/Detection2DArray])

	The detection message straight from the detection server.

* **`/yolo_predict/bounding_box_image`** ([sensor_msgs/Image])

	A image with a bounding box overlaid. Used for debugging the object detector.

### Parameters

* **`camera_id`** (string, default: "0")

	The ID of the camera assigned to this prediction node. The purpose of this being the support of multiple cameras.

* **`image_topic`** (string, default: "/camera/rgb/image_raw")

	The incoming image topic for the prediction node to subscribe to.

* **`depth_image_topic`** (string, default: "/camera/depth_registered/image_raw", optional)

	The incoming depth topic for the prediction node to subscribe to. This is only applicable to when `image_type` is set to `rgbd`.

* **`image_type`** (string, default: "rgb")

	Either `rgb` or `rgbd` if using depth.

## vision_pose

The vision_pose node subscribes to the detection topic and publishes tracked objects.

![thing](images/tracking.png)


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
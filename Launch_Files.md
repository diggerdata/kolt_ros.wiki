The following section describes the various launch files and properties for each as part of KOLT.

The following launch files are included as part of KOLT:
* [**k_server.launch**](#k_server-launch): Launches the object detection server.
* [**yr_train.launch**](#yr_train-launch): Train YOLOv2 on a new dataset.
* [**k_[model]_camera.launch**](#k_[model]_camera-launch): The main launch file for KOLT.

## k_server.launch
Launches the vision processing server. This server runs the object detection algorithm and creates a queue of images to process. 
    
### yolo_server

- **`n_gpu`** [`int`] Sets the number of GPUs to use to make the prediction. These must be available to the system. Default: `1`.
    > **Note:** In order to determine the number of GPUs available to the system run:
    > ```bash
    > nvidia-smi
    > ```
- **`backend`** [`str`] The backend network structure to use. Available types include:
  -  `tiny_yolo`
  -  `squeeze_net`
  -  `mobile_net`
  -  `full_yolo`
  -  `inception3`

    For a full description of each backend see [backends](#). Default: `full_yolo`.
- **`input_size`** [`int`] The input size of the image to the neural network (`input_size`, `input_size`). This value needs to match the value when training the network. Default: `416`.
- **`labels`** [`rosparam`] An array of objects to detect. There can be fewer objects in this list than the network was trained on. For example, if the network was trained on the COCO dataset with 80 object categories we might only want to detect `["person"]`. Default: `["trafficcone"]`.
- **`max_number_detections`** [`int`] The max number of detections the network will find per image. Just as with the `labels` this can be shorter than what the network was trained on. If it is shorter, the detections with the top `n` scores will be published. Default: `10`.
- **`anchors`** [`rosparam`] An array of anchor box values. After doing some clustering studies on ground truth labels, it turns out that most bounding boxes have certain height-width ratios. So instead of directly predicting a bounding box YOLOv2 predicts off-sets from a predetermined set of boxes with particular height and width ratios. These predetermined set of boxes are anchor boxes. This needs to match the value used when training the network. It is *highly* recommended that this parameter not be changed from the default value. Default: `[0.57273, 0.677385, 1.87446, 2.06253, 3.33843, 5.47434, 7.88282, 3.52778, 9.77052, 9.16828]`.
- **`weights_path`** [`str`] The folder to find the weights files. This includes backend weights and pretrained weights. Default: `$(find kolt)/weights`.
- **`weight_file`** [`str`] The pretrained weight file (without a `/`) within the specified `weights_path`. Default: `N/A`.

## yr_train.launch 
Launches the training session for YOLO. This node trains YOLO with a given backend on a a set of training images.

### yolo_train

- **`train_image_folder`** [`str`] The path to the training images folder (with a leading `/`). Default: `N/A`.
- **`train_annot_folder`** [`str`] The path to the training annotations folder (with a leading `/`). Annotations need to be in the VOC format. Default: `N/A`.
- **`valid_image_folder`** [`str`] (optional) The path to the validation images folder (with a leading `/`). Default: `N/A`.
- **`valid_annot_folder`** [`str`] (optional) The path to the validation annotations folder (with a leading `/`). Default: `N/A`.

> **Note:** If the validation images/annotation folders are not specified, the training data will be split 0.8/0.2 train/validation.

- **`n_gpu`** [`int`] Sets the number of GPUs to use for training. These must be available to the system. Default: `1`.
- **`backend`** [`str`] The backend network structure to use. Available types include:
  -  `tiny_yolo`
  -  `squeeze_net`
  -  `mobile_net`
  -  `full_yolo`
  -  `inception3`

    For a full description of each backend see [backends](#). Default: `full_yolo`.
- **`input_size`** [`int`] The input size of the image to the neural network (`input_size`, `input_size`). Default: `416`.
- **`max_number_detections`** [`int`] The max number of detections that can be made by the network at once. Default: `10`.
- **`anchors`** [`rosparam`] An array of anchor box values. After doing some clustering studies on ground truth labels, it turns out that most bounding boxes have certain height-width ratios. So instead of directly predicting a bounding box YOLOv2 predicts off-sets from a predetermined set of boxes with particular height and width ratios. These predetermined set of boxes are anchor boxes. It is *highly* recommended that this parameter not be changed from the default value. Default: `[0.57273, 0.677385, 1.87446, 2.06253, 3.33843, 5.47434, 7.88282, 3.52778, 9.77052, 9.16828]`.
- **`saved_weights_name`** [`str`] The filename and path to save the weights to. Default: `N/A`.
- **`labels`** [`rosparam`] An array of labels to train on. Every member of this list needs to be in the specified dataset.  Default: `["trafficcone"]`.
- **`train_times`** [`int`] The number of times to cycle through the training dataset. This is helpful for smaller datasets.  Default: `8`.
- **`valid_times`** [`int`] The number of times to cycle through the validation dataset. Default: `1`.
- **`nb_epochs`** [`int`] The number of epochs to train the network with. Default: `50`.
- **`learning_rate`** [`double`] The base learning rate of the [Adam optimizer](https://keras.io/optimizers/#adam). Default: `1e-4`.
- **`batch_size`** [`int`] The number of images to read in each batch. Default: `16`.
- **`warmup_epochs`** [`int`] The number of initial epochs during which the sizes of the 5 boxes in each cell is forced to match the sizes of the 5 anchors. Doing this often improves accuracy. Default: `3`.
- **`object_scale`** [`double`] How much to penalize wrong predictions of object predictor confidence. Default: `5.0`.
- **`no_object_scale`** [`double`] How much to penalize wrong predictions of confidence of non-object predictors. Default: `1.0`.
- **`coord_scale`** [`double`] How much to penalize wrong position and size predictions (x, y, w, h). Default: `1.0`.
- **`class_scale`** [`double`] How much to penalize a wrong class prediction. Default: `1.0`.

## k_[model]_camera.launch

Launches the main KOLT instance, including the `yolo_server` node, the `yolo_predict` node, and the `vision_pose` node.

### yolo_predict

- **`camera_id`** [`str`] The ID of the camera assigned to this prediction node. The purpose of this being the support of multiple cameras. Default: `0`.
- **`image_topic`** [`str`] The incoming image topic for the prediction node to subscribe to. Default: `/camera/rgb/image_raw`.
- **`depth_image_topic`** [`str`] (optional) The incoming depth topic for the prediction node to subscribe to. This is only applicable to when `image_type` is set to `rgbd`. Default: `/camera/depth_registered/image_raw`.
- **`image_type`** [`str`] Either `rgb` or `rgbd` if using depth. Default: `rgb`.

### vision_pose

- **`camera_type`** [`str`] Sets the camera type. This is used for image type conversion. Options include:
  - `zed` For the ZED camera.
  - `rs` For the Intel RealSense D435.
    
    Default: `zed`.
- **`camera_frame`** [`str`] The base frame of the RGBD image. Default: `zed_left_camera_frame`.
- **`detection_topic`** [`str`] The topic on which detections are published. Default: `/yolo_predict/detected`.
- **`odom_topic`** [`str`] The topic on which odometry of the camera frame is published. Default: `/odom`.
- **`horiz_fov`** [`double`] The horizontal field of view of the camera. This can be obtained from your camera's datasheet. Default: `85.0`.
- **`vert_fov`** [`double`] The vertical field of view of the camera. This can be obtained from your camera's datasheet. Default: `54.0`.
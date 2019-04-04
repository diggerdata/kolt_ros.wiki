* **k_server.launch:** launches the vision processing server. This server runs the object detection algorithm and creates a queue of images to process. 
    
    **yolo_server**

     - **`n_gpu`** [`int`] Determines the number of GPUs to use to make the prediction. These must be available to the system. Default: `1`.
        > **Note:** In order to determine the number of GPUs available to the system run:
        > ```bash
        > nvidia-smi
        > ```
    - **`backend`** [`str`] The backend network structure to use. Available types include:
      -  `tiny_yolo` Description about tiny_yolo.
      -  `squeeze_net` Description about squeeze_net.
      -  `mobile_net` Description about mobile_net.
      -  `full_yolo` Description about full_yolo.
      -  `inception3` Description about inception3.
    
        Default: `full_yolo`.
     - **`input_size`** [`int`] The input size of the image to the neural network (`input_size`, `input_size`). This value needs to match the value when training the network. Default: `416`.
     - **`labels`** [`rosparam`] An array of objects to detect. There can be fewer objects in this list than the network was trained on. For example, if the network was trained on the COCO dataset with 80 object categories we might only want to detect `["person"]`. Default: `["trafficcone"]`.
     - **`max_number_detections`** [`int`] The max number of detections the network will find per image. Just as with the `labels` this can be shorter than what the network was trained on. If it is shorter, the detections with the top scores will be published. Default: `10`.
     - **`anchors`** [`rosparam`] An array of anchor box values. After doing some clustering studies on ground truth labels, it turns out that most bounding boxes have certain height-width ratios. So instead of directly predicting a bounding box YOLOv2 predicts off-sets from a predetermined set of boxes with particular height and width ratios. These predetermined set of boxes are anchor boxes. It is *highly* recommended that this parameter not be changed from the default value. Default: `[0.57273, 0.677385, 1.87446, 2.06253, 3.33843, 5.47434, 7.88282, 3.52778, 9.77052, 9.16828]`.
     - **`weights_path`** [`str`] The folder to find the weights files. This includes backend weights and pretrained weights. Default: `$(find kolt)/weights`.
     - **`weight_file`** [`str`] The pretrained weight file (without a `/`) within the specified `weights_path`. Default: `N/A`.

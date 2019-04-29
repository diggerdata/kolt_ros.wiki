This API describes the low-level function details. The following files and their associated classes and methods include:

* [**frontend.py**](#frontend-py): Includes the `YOLO` class and all methods associated with this model.
  * [YOLO](#yolo): Defines the YOLOv2 algorithm with support for multiple neural network backend architectures.
* [**utils.py**](#utils-py): A file containing utility classes and methods.
  * [BoundBox](#boundbox): Defines a bounding box prediction.
  * [WeightReader](#weightreader): Reads weights from a `h5py` weight file.
  * [bbox_iou](#bbox_iou): Finds the intersection over union of a predicted bounding box.
  * [draw_boxes](#draw_boxes): Draws boxes with labels and the confidence score on top.
  * [decode_netout](#draw_boxes): Decodes the output from YOLOv2 and produces `BoundBox` objects.
  * [_interval_overlap](#_interval_overlap): An internal function for calculating the interval overlap between to points on an axis.
* [**kalman_filter.py**](#kalman_filter-py): Contains the `KalmanFilter` class.
  * [KalmanFilter](#kalmanfilter): The class for a CV-model Kalman filter.
* [**tracker.py**](#tracker-py): All tracking-related classes and methods are housed in this file.
  * [Track](#track): A class to define a tracked object.
  * [Tracker](#tracker): A class to keep track of tracked objects.

## frontend.py

This file includes the `YOLO` class and all methods associated with this model.

### YOLO

This class defines the YOLOv2 algorithm with support for multiple neural network backend architectures.

The `YOLO` class has the following methods:
* [**YOLO.custom_loss**](#yolo-custom_loss): A custom loss function for YOLOv2.
* [**YOLO.load_weights**](#yolo-load_weights): A function to load the backend weights.
* [**YOLO.train**](#yolo-train): Train YOLOv2 on a given dataset using the `custom_loss` function
* [**YOLO.evaluate**](#yolo-evaluate): Evaluate a trained model on a given dataset.
* [**YOLO.predict**](#yolo-predict): Run model with a given image input.

#### Arguments

* **`backend`** (object): The backend to use. See [backends](Backends) for a description of possible backends.
* **`backend_path`** (str): The path to the backend weights file.
* **`input_size`** (int): The input size of the neural network, ie. the size of the input image. For YOLOv2 this is typically `416`.
* **`labels`** (list): A list of possible labels to train the network on. For example: `["person", "car", "cat"]`.
* **`max_box_per_image`** (int): The maximum number of detections to be made at once.
* **`anchors`** (list): An array of anchor box values. After doing some clustering studies on ground truth labels, it turns out that most bounding boxes have certain height-width ratios. So instead of directly predicting a bounding box YOLOv2 predicts off-sets from a predetermined set of boxes with particular height and width ratios. These predetermined set of boxes are anchor boxes. This needs to match the value used when training the network. A typical value is `[0.57273, 0.677385, 1.87446, 2.06253, 3.33843, 5.47434, 7.88282, 3.52778, 9.77052, 9.16828]`.
* **`n_gpu`** (int): The number of GPUs to use for training or prediction. Default: `1`.

#### YOLO.custom_loss

A custom loss function as defined in [YOLO9000: Better, Faster, Stronger](https://arxiv.org/abs/1612.08242). This function gets fed into the training function by:
```python    
self.mgpu_model.compile(loss=self.custom_loss, optimizer=optimizer)
```

This is called in the `YOLO.train()` function.

##### Arguments

* **`y_true`** (numpy.array): The actual dataset labels.
* **`y_pred`** (numpy.array): The predicted dataset labels.

##### Returns

**`tf.cond()`**: Returns `lambda: loss_xy + loss_wh + loss_conf + loss_class + 10` if the prediction is `true` and `lambda: loss_xy + loss_wh + loss_conf + loss_class` if the prediction is `false`.

#### YOLO.load_weights

A function to load the backend weights.

The following is an example usage:
```python    
YOLO.load_weights('path/to/weights.h5')
```

This is called in the `YOLO.train()` function.

##### Arguments

* **`weight_path`** (str): The path to the weight file. This file must be an `h5py` file.

#### YOLO.train

Train YOLOv2 on a given dataset using the `custom_loss` function defined above. This can be called as follows:
```python    
YOLO.train(
    train_imgs = train_imgs,
    valid_imgs = valid_imgs,
    train_times = train_times,
    valid_times = valid_times,
    nb_epochs = nb_epochs, 
    learning_rate = learning_rate, 
    batch_size = batch_size,
    warmup_epochs = warmup_epochs,
    object_scale = object_scale,
    no_object_scale = no_object_scale,
    coord_scale = coord_scale,
    class_scale = class_scale,
    saved_weights_name = saved_weights_name,
    debug = False)
```

##### Arguments

* **`train_imgs`** (list): The list of images to train the model.
* **`valid_imgs`** (list): The list of images used to validate the model.
* **`train_times`** (int): The number of time to repeat the training set, often used for small datasets.
* **`valid_times`** (int): The number of times to repeat the validation set, often used for small datasets.
* **`nb_epochs`** (int): The number of epochs to train the network with.
* **`learning_rate`** (double): The base learning rate of the [Adam optimizer](https://keras.io/optimizers/#adam).
* **`batch_size`** (int): The number of images to read in each batch.
* **`warmup_epochs`** (int): The number of initial epochs during which the sizes of the 5 boxes in each cell is forced to match the sizes of the 5 anchors. Doing this often improves accuracy.
* **`object_scale`** (double):  How much to penalize wrong predictions of object predictor confidence.
* **`no_object_scale`** (double):  How much to penalize wrong predictions of confidence of non-object predictors.
* **`coord_scale`** (double): How much to penalize wrong position and size predictions (x, y, w, h).
* **`class_scale`** (double):  How much to penalize a wrong class prediction.
* **`saved_weights_name`** (str): The filename and path to save the weights to. Default: `best_weights.h5`.
* **`debug`** (bool): Whether to show `verbose` output from Keras. Default: `False`.

#### YOLO.evaluate

Evaluate a trained model on a given dataset. The mAP score can be derived from the output using:
```python
# valid_generator is a Keras BatchGenerator
average_precisions = evaluate(valid_generator)
mAP = sum(average_precisions.values()) / len(average_precisions)
```

##### Arguments

* **`generator`** (BatchGenerator): The generator that represents the dataset to evaluate.
* **`iou_threshold`** (double): The threshold used to consider when a detection is positive or negative. Default: `0.3`.
* **`score_threshold`** (double): The score confidence threshold to use for detections. Default: `0.3`.
* **`max_detections`** (double): The maximum number of detections to use per image. Default: `100`.
* **`save_path`** (str): The path to save images with visualized detections to. Default: `None`.

##### Returns

**`dict`**: A dict mapping class names to mAP scores.

#### YOLO.predict

Run the model on a given image input.

An example usage is:
```python
# image is a numpy.array
bboxes = model.predict(image)
```

##### Arguments

* **`image`** (np.array): The input image to have the trained YOLOv2 object detector run on.

##### Returns

**`list`**: A list of [`BoundBox`](#boundbox) objects.

## utils.py

A file containing utility classes and methods.

The `utils.py` file contains the following classes and methods:
* [**BoundBox**](#boundbox): Defines a bounding box prediction.
* [**WeightReader**](#weightreader): Reads weights from a `h5py` weight file.
* [**bbox_iou**](#bbox_iou): Finds the intersection over union of a predicted bounding box.
* [**draw_boxes**](#draw_boxes): Draws boxes with labels and the confidence score on top.
* [**decode_netout**](#draw_boxes): Decodes the output from YOLOv2 and produces `BoundBox` objects.
* [**_interval_overlap**](#_interval_overlap): An internal function for calculating the interval overlap between to points on an axis.

### BoundBox

The `BoundBox` class defines a bounding box prediction.

The `BoundBox` class contains the following methods:
* [**BoundBox.get_label**](#boundbox-get_label): A getter for the label attached to the bounding box.
* [**BoundBox.get_all_labels**](#boundbox-get_all_labels): A getter for all labels attached to the bounding box.
* [**BoundBox.get_score**](#boundbox-get_score): A getter for the score associated with the highest confidence label.
* [**BoundBox.get_xy_score**](#boundbox-get_xy_score): A getter for the positional score associated with the highest confidence label.
* [**BoundBox.get_xy_center**](#boundbox-get_xy_center): A getter for the coordinates of the center of the bounding box.
* [**BoundBox.get_xy_extents**](#boundbox-get_xy_extents): A getter for the size (width, height) of the bounding box.

#### Arguments

* **`xmin`** (int): The minimum box dimension on the x-axis.
* **`ymin`** (int): The minimum box dimension on the y-axis.
* **`xmax`** (int): The maximum box dimension on the x-axis.
* **`ymax`** (int): The maximum box dimension on the y-axis.
* **`c`** (dict): The confidence scores of the bounding box prediction.
* **`classes`** (dict): The confidence scores of the class prediction.

#### BoundBox.get_label

A getter for the label attached to the bounding box. It finds the label associated with the highest class confidence score.

##### Returns

**`str`**: The class label of the bounding box.

#### BoundBox.get_all_labels

A getter for all labels attached to the bounding box. 

##### Returns

**`dict`**: Classes and their associated confidence scores.

#### BoundBox.get_score

A getter for the score associated with the highest confidence label.

##### Returns

**`double`**: Score of the highest confidence label.

#### BoundBox.get_xy_score

A getter for the positional score associated with the highest confidence label.

##### Returns

**`double`**: Positional score of the highest confidence label.

#### BoundBox.get_xy_center

A getter for the coordinates of the center of the bounding box.

##### Returns

* **`int`**: The x-coordinate of the center of the bounding box in pixels.
* **`int`**: The y-coordinate of the center of the bounding box in pixels.

#### BoundBox.get_xy_extents

A getter for the size (width, height) of the bounding box.

##### Returns

* **`int`**: The width of the bounding box in pixels.
* **`int`**: The height of the bounding box in pixels.

### WeightReader

Reads weights from a `h5py` weight file.

The `WeightReader` class contains the following methods:
* [**WeightReader.read_bytes**](#weightreader-read_bytes): Reads a given number of bytes from the specified weights file.
* [**WeightReader.reset**](#weightreader-reset): Resets the reader offset value.

#### Arguments

* **`weight_file`** (str): The path to the `h5py` weight file.

#### WeightReader.read_bytes

Reads a given number of bytes from the specified weights file.

##### Arguments

* **`size`** (int): The number of bytes to read.

##### Returns

**`list`**: The read weights.

#### WeightReader.reset

Resets the reader offset value.

##### Returns

**`list`**: The read weights.

### bbox_iou

Finds the intersection over union of a predicted bounding box. Predicted bounding boxes that heavily overlap with the ground-truth bounding boxes have higher scores than those with less overlap.

The following is an example usage:
```python
iou = bbox_iou(shifted_box, anchor)
```

#### Arguments

* **`box1`** (BoundBox): Bounding box one.
* **`box2`** (BoundBox): Bounding box two.

#### Returns

**`double`**: The IOU of the two input bounding boxes.

### draw_boxes

Draws boxes with labels and the confidence score on top. This uses the OpenCV drawing functions.

The following is an example usage:
```python
image = draw_boxes(image, detections)
```

#### Arguments

* **`image`** (np.array): Bounding box one.
* **`boxes`** (BoundBox): Bounding box two.
* **`labels`** (BoundBox): Bounding box two.

#### Returns

**`np.array`**: The input image with bounding boxes drawn over it.

### decode_netout

Decodes the output from YOLOv2 and produces `BoundBox` objects.

The following is an example usage:
```python
max_box_per_image = 10
input_image = np.expand_dims(image[:,:,::-1], 0)
dummy_array = np.zeros((1, 1, 1, 1, max_box_per_image, 4))
netout = model.predict([input_image, dummy_array])[0]
boxes = decode_netout(netout, anchors, nb_class, max_box_per_image)
```

This example takes an input image, makes a prediction using the model, and decodes the output from the network to get a list of `BoundBox` objects.

#### Arguments

* **`netout`** (np.array): The output from the neural network.
* **`anchors`** (list): An array of anchor box values.
* **`nb_class`** (int): The number of object classes.
* **`max_box_per_image`** (int): The maximum number of detections per image.
* **`obj_threshold`** (double): The confidence score threshold.
* **`nms_threshold`** (double): The IOU threshold.

#### Returns

**`list`**: A sorted list in descending order of detected `BoundBox` objects.

### _interval_overlap

An internal function for calculating the interval overlap between to points on an axis.

The following is an example usage:
```python
intersect_w = _interval_overlap([box1.xmin, box1.xmax], [box2.xmin, box2.xmax])
```

This example gets the interval overlap for the width of a bounding box.

#### Arguments

* **`interval_a`** (list): A list with the contents `[box1._min, box1._max]`
* **`interval_b`** (list): A list with the contents `[box2._min, box2._max]`.

#### Returns

**`double`**: The interval overlap.

## kalman_filter.py

This file only contains the `KalmanFilter` class.

### KalmanFilter

The Kalman filter in KOLT uses a *CV* (constant velocity) model, which assumes the
velocity of the tracked object remains constant. This model is ideal for stationary objects
and the short-term tracking of moving objects.

The `KalmanFilter` class has the following methods:
* [**KalmanFilter.predict**](#kalmanfilter-predict): The prediction step for the Kalman filter.
* [**KalmanFilter.correct**](#kalmanfilter-correct): The update (or correction) step for the Kalman filter.

#### Arguments

* **`rate`** (int): The rate in Hz at which the Kalman filter is updated. Default: `10`.
* **`ra`** (double): The measurement noise covariance value. This is used for all three axes. Default: `1.5`.
* **`sv`** (double): The process noise covariance value. This is used for all three axes. Default: `3.0`.

#### KalmanFilter.predict

The prediction step for the Kalman filter. This method:

1. Projects the state ahead.
2. Projects the error covariance ahead.

##### Returns

**`np.matrix`**: The Kalman state after the prediction step.

#### KalmanFilter.correct

The update (or correction) step for the Kalman filter. This method:

1. Computes the Kalman gain.
2. Updates the estimate.
3. Updates the error covariance.

##### Arguments

* **`m`** (np.array): A column vector of measured values.
* **`flag`** (bool): If this value is `True` the measured values are used for the update step. If `False` the measured values are set to the last predicted state.

##### Returns

**`np.matrix`**: The Kalman state after the update (correction) step.

## tracker.py

All tracking-related classes and methods are housed in this file.

The `tracker.py` file contains the following classes and methods:
* [**Track**](#track): A class to define a tracked object.
* [**Tracker**](#tracker): A class to keep track of tracked objects.

### Track

A class to define a tracked object. Each tracked object gets assigned a tracking ID and maintains a trace path.

#### Arguments

* **`prediction`** (int): Predicted state of objects to be tracked.
* **`track_id_count`** (int): The current number of tracked objects when this tracked object was created. This gets translated to the `track_id`.

### Tracker

A class to keep track of tracked objects. This has an `update` method to be run at each timestep to update all tracked objects.

The `Tracker` class has the following methods:
* [**Tracker.update**](#tracker-update): Updates all tracked objects at each timestep. 

#### Arguments

* **`dist_thresh`** (int): The distance threshold to allow for tracked objects to be associated between frames. If the distance is exceeded a new tracked object is created.
* **`max_frames_to_skip`** (int): The maximum allowed frames to be skipped where the tracked object is not detected before the tracked object is deleted.
* **`max_trace_length`** (int): The maximum length of the of the stored path history for each tracked object.
* **`track_id_count`** (int): The track ID starting value.
* **`rate`** (int): The rate at which updates are made. This is fed into the Kalman filter for `dt`.
* **`ra`** (double): The measurement noise covariance value. This is used for all three axes. Default: `1.5`.
* **`sv`** (double): The process noise covariance value. This is used for all three axes. Default: `3.0`.

#### Tracker.update

Updates all tracked objects at each timestep. It performs the following steps:

1. Create a new tracked object if no tracked objects are found.
2. Calculate the cost using sum of square distance between predicted and detected centroids.
3. Using Hungarian Algorithm, assign the correct detected measurements to predicted tracked objects. See https://en.wikipedia.org/wiki/Hungarian_algorithm.
4. Identify detected objects with no tracked object assignment, if any.
5. If tracks are not detected for for `max_frames_to_skip`, remove them.
6. Start new tracked objects for objects with no assignment.
7. Update the Kalman filter state, `last_results`, and paths for each tracked object.

##### Arguments

* **`detections`** (np.array): A column vector of tracked object positions (x, y, z).

##### Returns

* **`list`**: A list of predicted positions of objects.
* **`dict`**: A dict of paths in the form `{'track_id': [path_list]}`.
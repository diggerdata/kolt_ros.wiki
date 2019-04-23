KOLT requires the use of an RGBD data source. It has been tested with:

* [Intel RealSense D435](https://store.intelrealsense.com/buy-intel-realsense-depth-camera-d435.html)
* [ZED Camera](https://www.stereolabs.com/zed/)

Run KOLT with a ZED camera using

	roslaunch kolt yr_zed_camera.launch

If using a RealSense camera D435, launch KOLT using

	roslaunch kolt k_rs_camera.launch

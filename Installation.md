The following section explains the setup and installation of KOLT.

The installation and setup process is divided into the following sections:
* [**Dependencies**](#dependencies): How to install the necessary software dependencies to run KOLT.
* [**Building**](#building): Details on how to build KOLT.

### Download the Repository

Clone the repository into your catkin workspace src folder:

	cd catkin_ws/src
	git clone https://github.com/diggerdata/kolt_ros.git

### Dependencies

- Ubuntu 18.04
- [Robot Operating System (ROS) Melodic](http://wiki.ros.org)
	> **Warning:** KOLT also works with ROS Kinetic. However, this has not been tested for a while so use at your own risk.
- NVIDIA proprietary graphics driver
- [CUDA 10.0](https://developer.download.nvidia.com/compute/cuda/repos/ubuntu1804/x86_64/cuda-repo-ubuntu1804_10.1.105-1_amd64.deb)
	
	Install CUDA 10.0:
	```bash
	sudo dpkg -i cuda-repo-ubuntu1804_10.0.130-1_amd64.deb
	sudo apt-key adv --fetch-keys https://developer.download.nvidia.com/compute/cuda/repos/ubuntu1804/x86_64/7fa2af80.pub
	sudo apt update
	sudo apt install cuda
	```
- [cuDNN 7.5.0 for CUDA 10.0](https://developer.nvidia.com/cudnn)
	
	To install follow the installation instructions on the NVIDIA website. This usually involves copying and pasting the files into the CUDA installation directory and replacing any files there.
- [Vision Msgs](https://github.com/Kukanani/vision_msgs)
	
	Install the Vision msgs package: 

		cd catkin_ws/src
		git clone https://github.com/Kukanani/vision_msgs.git

#### Python Packages

- [Tensorflow GPU](https://www.tensorflow.org/install/gpu)
- [Keras](https://keras.io/)
- [numpy](https://www.numpy.org/)
- [scipy](https://www.scipy.org/)
- [scikit-learn](https://scikit-learn.org/stable/)
- [opencv-python](https://pypi.org/project/opencv-python/)
- [h5py](https://pypi.org/project/h5py/)
- [imgaug](https://github.com/aleju/imgaug)

Install the PIP packages using the `requirements.txt` file:
```bash
cd catkin_ws/src/kolt_ros
pip install -r requirements.txt
```

### Building

To build from source, clone the latest version from this repository into your catkin workspace and compile the package using

	cd ../
	catkin_make
I developed voxelDCGAN using [TensorFlow](https://www.tensorflow.org/). TensorFlow is Google's machine learning library which is available mainly in Python (programming language).

## Setup

To run the code, you first need to install Python. I recommend that you install Python through [pyenv](https://github.com/pyenv/pyenv) because it is easy to manage Python versions. Please follow [here](https://github.com/pyenv/pyenv#basic-github-checkout) for the installation of pyenv. After you have installed pyenv, you can install Python with the following command:
```
$ pyenv install 2.7.12
```
If you don't get any error messages, Python has been installed.

The next step is to install three Python packages:
* [tensorflow](https://github.com/tensorflow/tensorflow)
* [numpy](https://github.com/numpy/numpy)
* [binvox-rw-py](https://github.com/dimatura/binvox-rw-py)

The commands to install tensorflow and numpy are the following:
```
$ pip install tensorflow
$ pip install numpy
```
In case you run the code on GPUs, you need to install TensorFlow with GPU support:
```
$ pip install tensorflow-gpu
```
If you have troubles with installing TensorFlow, please see [official installation guide](https://www.tensorflow.org/install/).

Binvox-rw-py can not be installed using pip now. You can install this package by putting ```binvox_rw.py``` to your project folder or copying it to site-packages directory. In this case, you just put it in ```voxel-dcgan``` folter and rename it to ```binvox.py```.

## Training

Once you have installed Python and the packages described above, next we train the generator and the discriminator.
To train the networks, you just run ```train.py```:
```
$ python train.py
```
It takes about 6 hours to get good results on NVIDIA GeForce GTX TITAN X GPU.

## Visualization

Coming soon.

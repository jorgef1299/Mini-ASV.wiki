# Tutorials
## Obtaining the Source Code

Let's start by cloning this repository to the Desktop folder.

``cd $HOME/Desktop && git clone https://github.com/jorgef1299/Mini-ASV``

After cloning is finished, the source code will be available in $HOME/Desktop/Mini-ASV/DUNE

## Build Dune
Firstly, you should create a dedicated folder for DUNE's source code and compiled binaries (on user **root**).

``sudo mkdir /opt/lsts/dune``

Now, create one folder for the compiled binaries.

``cd /opt/lsts/dune && sudo mkdir build`` 

And copy DUNE's source code to the main folder.

``sudo cp $HOME/Desktop/Mini-ASV/DUNE .``

At this point, you should have:
- dune
  - DUNE
  - build

## Build and install OpenCV from source
### Install required packages
```
sudo apt-get update
sudo apt-get install build-essential
sudo apt-get install cmake git libgtk2.0-dev pkg-config \
                     libavcodec-dev libavformat-dev libswscale-dev \
                     python-dev python-numpy libtbb2 libtbb-dev libjpeg-dev \
                     libpng-devlibtiff-dev libjasper-dev libdc1394-22-dev
```

### Get the OpenCV source code and prepare the build
```
mkdir ~/src
cd ~/src
git clone https://github.com/opencv/opencv.git
cd opencv
mkdir build && cd build
```

### Build and Install
```
cmake -D CMAKE_BUILD_TYPE=RELEASE \
      -D CMAKE_INSTALL_PREFIX=/usr/local \
      -D INSTALL_PYTHON_EXAMPLES=ON \
      -D INSTALL_C_EXAMPLES=ON ..
```

If no error has ocurred, continue with the build.

``make -j$(nproc)``

Now, we are ready to install OpenCV on the system.

`` sudo make install``




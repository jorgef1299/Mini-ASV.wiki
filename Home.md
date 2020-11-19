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

## Install Librpip

In order to generate 2 PWMs to control the thrusters of the vehicle, we will use the librpip library as a bridge to implement 2 hardware PWMs.

The library package can be downloaded using this [link](http://librpip.frasersdev.net/wp-content/uploads/2016/06/librpip-0.4.0.tar.gz).

### Build and install

```
cd $HOME/Downloads
tar xvzf librpip-x.y.z.tar.gz
cd librpip-x.y.z
./configure
make
sudo make install
```

### Configure PWMs

To configure the two PWMs on the GPIO pins 12 and 13, open the file **/boot/config.txt** and append the following line:

``dtoverlay=pwm-2chan,pin=12,func=4,pin2=13,func2=4``

Now, to configure the system just call the librpip pwm script from **/etc/rc.local** by adding it before the ‘exit 0’ like so:

```
/usr/local/bin/librpip-util/librpip-pwm-init

exit 0
```

To finish this topic, we just need to replace the content of /usr/local/bin/librpip-util/librpip-pwm-init by the one presented in the file $HOME/Desktop/Mini-ASV/librpip-pwm-init.

``cat $HOME/Desktop/Mini-ASV/librpip-pwm-init > /usr/local/bin/librpip-util/librpip-pwm-init``

At this moment, you RPi will enable the PWMs at each boot up. You should reboot and make sure everything happened automatically. If all is good, a PWM0 and PWM1 directories should be in /sys/class/pwm/pwmchip0 with rw access.

## Run DUNE

In the final version of the vehicle, it's a good idea to **run DUNE automatically after the boot**.

To do that, you have to copy the dune script that is on $HOME/Desktop/Mini-ASV to /usr/bin.

```
sudo cp $HOME/Desktop/Mini-ASV/dune /usr/bin
cd /usr/bin
sudo chmod 755 dune
```

Next, you have to add that script to **/etc/rc.local**, in order to start running DUNE after each boot.
Just append the first line of the following code, before the "exit 0".
```
dune start &
exit 0
```

If, on the other hand, you want to **manually run DUNE**, you can do it in the hardware or simulation modes. 

``cd /opt/lsts/dune/build/``

And now, choose one of the following options:

``./dune-launcher -m -p Hardware -c mini-asv``

``./dune-launcher -m -p Simulation -c mini-asv``


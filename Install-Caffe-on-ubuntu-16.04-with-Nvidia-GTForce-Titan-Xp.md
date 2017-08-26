## Install OpenCV3.2
Follow the instruction on this website https://github.com/BVLC/caffe/wiki/OpenCV-3.2-Installation-Guide-on-Ubuntu-16.04

    wget https://github.com/opencv/opencv/archive/3.2.0.zip
    mkdir build
    cd build/ 

## Install opencv_contrib

Download the opencv extension library from

    wget https://github.com/opencv/opencv_contrib/archive/master.zip

Then install opencv and its extra module library by
    
    cmake -D CMAKE_BUILD_TYPE=RELEASE -D CMAKE_INSTALL_PREFIX=/usr/local -D FORCE_VTK=ON -D WITH_TBB=ON -D WITH_V4L=ON -D WITH_QT=ON -D WITH_OPENGL=ON -D WITH_CUBLAS=ON -D CUDA_NVCC_FLAGS="-D_FORCE_INLINES" -D WITH_GDAL=ON -D OPENCV_EXTRA_MODULES_PATH=<opencv_contrib>/modules -D WITH_XINE=ON -D BUILD_EXAMPLES=ON ..

    make -j

## Install Caffe
This is the only guidance I used to install caffe: https://github.com/BVLC/caffe/wiki/Ubuntu-16.04-or-15.10-Installation-Guide#the-gpu-support-prerequisites
# Linux Build Instructions

## Identify Linux Components

* Linux **Version** Info

  + **Ubuntu**
  ```
  cat /etc/lsb-release && uname -a
  ```

  + **CentOS**
  ```
  cat /etc/os-release && uname -a
  ```

* Linux **CPU** & **GPU** Info

  + **Ubuntu**
  ```
  cat /proc/cpuinfo && lspci  -v -s  $(lspci | grep ' VGA ' | cut -d" " -f 1)
  ```

  + **CentOS**
  ```
  cat /proc/cpuinfo && /sbin/lsmod | grep gpu
  ```

## Prerequisites

* Linux distribution
  + **Ubuntu** - `16.04` / `18.04` / `20.04`
  + **CentOS** - `7` / `8`
* Install [ROCm](https://rocmdocs.amd.com/en/latest/Installation_Guide/Installation-Guide.html) 
* CMake 2.8 or newer [download](http://cmake.org/download/)
* ROCm CMake, MIOpenGEMM & MIOpen for `Neural Net Extensions` ([vx_nn](amd_openvx_extensions/amd_nn#openvx-neural-network-extension-library-vx_nn))
* Qt Creator for [Cloud Inference Client](apps/cloud_inference/client_app/README.md)
* [Protobuf](https://github.com/google/protobuf) for inference generator & model compiler
  + install `libprotobuf-dev` and `protobuf-compiler` needed for vx_nn
* [OpenCV 3.4](https://github.com/opencv/opencv/releases/tag/3.4.0)
  + Set `OpenCV_DIR` environment variable to `OpenCV/build` folder
* [FFMPEG n4.0.4](https://github.com/FFmpeg/FFmpeg/releases/tag/n4.0.4) - Optional
  + FFMPEG is required for amd_media & mv_deploy modules
* [RALI](rali#prerequisites) Prerequisites

## Build and Install

### Using `apt-get` / `yum`

* [ROCm supported hardware](https://github.com/RadeonOpenCompute/ROCm#hardware-and-software-support)
* Install [ROCm](https://rocmdocs.amd.com/en/latest/Installation_Guide/Installation-Guide.html)
* On `Ubuntu`
  ``` 
  sudo apt-get install mivisionx
  ```
* On `CentOS`
  ``` 
  sudo yum install mivisionx
  ```

  **Note:**
  * `vx_winml` is not supported on `linux`
  * source code will not available with `apt-get` / `yum` install
  * the installer will copy
    + executables into `/opt/rocm/mivisionx/bin` 
    + libraries into `/opt/rocm/mivisionx/lib`
    + OpenVX and module header files into `/opt/rocm/mivisionx/include`
    + model compiler, toolkit, & samples placed in `/opt/rocm/mivisionx`
  * Package (.deb & .rpm) install requires `OpenCV v3.4.0` to execute `AMD OpenCV extensions`

### Using `MIVisionX-setup.py`

* [ROCm supported hardware](https://github.com/RadeonOpenCompute/ROCm#hardware-and-software-support)
* Install [ROCm](https://rocmdocs.amd.com/en/latest/Installation_Guide/Installation-Guide.html)
* Use the below commands to set up and build MIVisionX
  
  + Clone MIVisionX
  ``` 
  git clone https://github.com/GPUOpen-ProfessionalCompute-Libraries/MIVisionX.git
  cd MIVisionX
  ```


  + Run Setup
  ``` 
  python MIVisionX-setup.py
  ```
  **Note:** 
    - use `--installer yum` for **CentOS**
    - This script only needs to be executed **once**


  ``` 
  mkdir build
  cd build
  cmake ../
  make -j8
  sudo make install
  ```
  **Note:** **vx_winml** is not supported on Linux

## Verify the Installation

* The installer will copy 
  + executables into `/opt/rocm/mivisionx/bin` 
  + libraries into `/opt/rocm/mivisionx/lib`
  + OpenVX and OpenVX module header files into `/opt/rocm/mivisionx/include`
  + Apps, Samples, Documents, Model Compiler, and Toolkit are placed into `/opt/rocm/mivisionx`

* Run the below sample to verify the installation

  **Canny Edge Detection**
  
  ``` 
  export PATH=$PATH:/opt/rocm/mivisionx/bin
  export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/opt/rocm/mivisionx/lib
  runvx /opt/rocm/mivisionx/samples/gdf/canny.gdf 
  ```
  **Note:** More samples are available in samples folder
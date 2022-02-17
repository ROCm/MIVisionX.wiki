# macOS Build Instructions

## Identify macOS components 

* macOS version

```
system_profiler SPSoftwareDataType && sw_vers && uname -a
```

* macOS CPU & GPU info

```
system_profiler SPDisplaysDataType && system_profiler SPHardwareDataType
```


## MIVisionX for macOS

* **Step-1:** Install [Homebrew](https://brew.sh)

```
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

* **Step-2:** Install [CMake](https://cmake.org)

```
brew install cmake
```

* **Step-3:** Clone [MIVisionX](https://gpuopen-professionalcompute-libraries.github.io/MIVisionX/) repository

```
git clone https://github.com/GPUOpen-ProfessionalCompute-Libraries/MIVisionX.git
```

* **Step-4:** Create a build directory

```
mkdir build && cd build
```

* **Step-5:** CMake & Build MIVisionX

```
cmake ../MIVisionX
make
```

## Prerequisites for MIVisionX with display

* Install OpenCV

```
brew install opencv
```

* Export OpenCV in your PATH - OpenCV Extension & RunVX Display

```
brew info opencv
```

* Export OpenSSL in your PATH - RunVX 

```
brew info openssl
```

## Verify Installation

<p align="center"><img width="60%" src="https://github.com/GPUOpen-ProfessionalCompute-Libraries/MIVisionX/raw/master/samples/images/canny_image.PNG" /></p>

```
./bin/runvx ../MIVisionX/samples/gdf/canny.gdf
```

## Tested Configurations

* macOS
    + Monterey `V-macOS-12.2.1`
* Homebrew `V-3.3.15`
* CMake `V-3.22.2`
* OpenCV `V-4.5.4`
* OpenSSL `V-3.0.1`

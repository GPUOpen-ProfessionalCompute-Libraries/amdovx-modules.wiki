See **[development workflow](https://github.com/GPUOpen-ProfessionalCompute-Libraries/amdovx-modules/wiki/Suggested-development-workflow)** page for developer instructions.

***

Here are some useful tutorial documents:
* [LOOM - part 1 - intro to 360 cameras](https://drive.google.com/file/d/0B3LydXF9N_Dhb18tRWZTQ1MtY1U/view?usp=sharing)
* [LOOM - part 2 - developing 3rd party LoomIO plug-ins](https://drive.google.com/file/d/0B3LydXF9N_DhY1JKRTdZdkdMWlU/view?usp=sharing)


***

## Getting Started with Neural Networks Inference Sample Application with ROCm

### Setup and run [annInferenceServer](https://github.com/GPUOpen-ProfessionalCompute-Libraries/amdovx-modules/blob/master/utils/annInferenceServer/README.md)
1. Recommended server configuration: EPYC(tm) processor with multiple Vega-based GPUs
2. Install Ubuntu 16.04 64-bit
3. [Install](https://github.com/RadeonOpenCompute/ROCm/blob/master/README.md#installing-from-amd-rocm-repositories) ROCm from AMD repositories
4. [amdovx-modules](https://github.com/GPUOpen-ProfessionalCompute-Libraries/amdovx-modules#build-using-cmake-on-linux-ubuntu-1604-64-bit-with-rocm): Checkout, Build, and Install
5. Add `/opt/rocm/bin` to `PATH` environment variable
6. Add `/opt/rocm/lib` to `LD_LIBRARY_PATH` environment variable
7. Run `/opt/rocm/bin/annInferenceServer`

### Setup and run [annInferenceApp](https://github.com/GPUOpen-ProfessionalCompute-Libraries/amdovx-modules/blob/master/utils/annInferenceApp/README.md)
1. Use another workstation for `annInferenceApp`
2. [Build](https://github.com/GPUOpen-ProfessionalCompute-Libraries/amdovx-modules#build-anninferenceapp-using-qt-creator) annInferenceApp
3. Run `annInferenceApp`
   * Connect to the server (use port 28282)
   * Upload CAFFE model (such as ResNet-50 for ImageNet)
     * Select `.prototxt`, `.caffemodel`, input dimensions, and other optional parameters
     * Click `Upload & Compile`
   * Run Inference
     * Select synset txt file with one name of each output label per line
     * Select input image folder (such as ImageNet validation data)
     * Click `Run`

# MIVisionX Inference

[MIVisionX](https://gpuopen-professionalcompute-libraries.github.io/MIVisionX/) toolkit is a set of comprehensive computer vision and machine intelligence libraries, utilities, and applications bundled into a single toolkit. AMD MIVisionX delivers highly optimized open-source implementation of the Khronos OpenVX™ and OpenVX™ Extensions along with Convolution Neural Net Model Compiler & Optimizer supporting ONNX, and Khronos NNEF™ exchange formats. The toolkit allows for rapid prototyping and deployment of optimized computer vision and machine learning inference workloads on a wide range of computer hardware, including small embedded x86 CPUs, APUs, discrete GPUs, and heterogeneous servers.

* [Inference with MIVisionX](#inference)
* [Accelerated Processing Unit](#accelerated-processing-unit)
* [Pre-requisites](#pre-requisites)

## Inference
[Neural Net Model Compiler & Optimizer](https://github.com/GPUOpen-ProfessionalCompute-Libraries/MIVisionX/tree/master/model_compiler#neural-net-model-compiler--optimizer) converts pre-trained neural network models to MIVisionX runtime code for optimized inference

<p align="center"><img width="80%" src="https://github.com/GPUOpen-ProfessionalCompute-Libraries/MIVisionX/raw/master/docs/images/modelCompilerWorkflow.png" /></p>

Pre-trained models in [ONNX](https://onnx.ai/), [NNEF](https://www.khronos.org/nnef), & [Caffe](http://caffe.berkeleyvision.org/) formats are supported by the model compiler & optimizer. The model compiler first converts the pre-trained models to AMD Neural Net Intermediate Representation (NNIR), once the model has been translated into AMD NNIR (AMD's internal open format), the Optimizer goes through the NNIR and applies various optimizations which would allow the model to be deployed on to target hardware most efficiently. Finally, AMD NNIR is converted into OpenVX C code, which could be compiled and deployed on any targeted AMD hardware.

<p align="center"><img width="80%" src="https://github.com/GPUOpen-ProfessionalCompute-Libraries/MIVisionX/raw/master/docs/images/frameworks.png" /></p>

## Accelerated Processing Unit
The AMD Accelerated Processing Unit (APU), formerly known as Fusion, is the term for a series of 64-bit microprocessors from AMD, designed to act as a central processing unit (CPU) and graphics processing unit (GPU) on a single die.

APUs targeted

* [AMD Ryzen™ Mobile Processors with Radeon™ Graphics](https://www.amd.com/en/products/ryzen-processors-laptop)
* [AMD Ryzen™ Embedded Processors with Radeon™ Graphics](https://www.amd.com/en/products/embedded-ryzen-series)
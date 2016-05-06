#Prerequisites

After you have [obtained the CUDA UDAT source code][1], you will need to make sure you also have the following installed:

- Microsoft Visual Studio 2013*
- NVIDIA's [CUDA Toolkit][2]

\* *Note: The version of Visual Studio you use is important, since NVIDIA currently does not support any newer versions like 2015 with their CUDA Toolkit yet.*

You will need to be using a Windows PC with an NVIDIA graphics card with CUDA technology. We have not tried compiling or running our code on any other operating system or IDE, and currently have no plans to do so nor support such alternative setups.

#Compiling the code

The Visual Studio project is already prepared and ready to compile. Simply go into the Build menu and hit Build Solution, and the code will be compiled.

[1]: https://github.com/kjarosz/new_cuda_udat/wiki/Getting-the-code
[2]: https://developer.nvidia.com/cuda-toolkit
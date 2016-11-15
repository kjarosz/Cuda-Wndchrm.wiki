#Prerequisites

After you have [obtained the CUDA UDAT source code][1], you will need to make sure you also have the following installed:

- Microsoft Visual Studio 2013*
- NVIDIA's [CUDA Toolkit][2]

\* *Note: The version of Visual Studio you use is important, since NVIDIA currently does not support any newer versions like 2015 with their CUDA Toolkit yet.*

You will need to be using a Windows PC with an NVIDIA graphics card with CUDA technology. We have not tried compiling or running our code on any other operating system or IDE, and currently have no plans to do so nor support such alternative setups.

#Compiling the code

The Visual Studio project is already prepared and ready to compile. Simply go into the Build menu and hit Build Solution, and the code will be compiled. This will produce udat_on_cuda.lib in the Release or Debug folder depending on which build you select.

In order to build your project against Cuda Wndchrm, you must create your own project and statically link the udat_on_cuda.lib file to your project. Be sure to link the right one depending on rather you're using a Debug or Release build. In addition, you will have to specify all the static cuda libraries and include third party dll libraries for libtiff3, libjpeg62, and libfftw3. In order to use Cuda Wndchrm from your code, make sure to specify the Cuda Wndchrm source code folder as an `Additional Include Directory`. This will allow you to use the headers from Cuda Wndchrm without having to copy them all into your own directory.

[1]: https://github.com/kjarosz/new_cuda_udat/wiki/Getting-the-code
[2]: https://developer.nvidia.com/cuda-toolkit
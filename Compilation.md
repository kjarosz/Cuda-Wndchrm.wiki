#Prerequisites

After you have [obtained the CUDA UDAT source code][1], you will need to make sure you also have the following installed:

- Microsoft Visual Studio 2013*
- NVIDIA's [CUDA Toolkit][2]

\* *Note: The version of Visual Studio you use is important, since NVIDIA currently does not support any newer versions like 2015 with their CUDA Toolkit yet.*

You will need to be using a Windows PC with an NVIDIA graphics card with CUDA technology. We have not tried compiling or running our code on any other operating system or IDE, and currently have no plans to do so nor support such alternative setups.

#Compiling the code

The Visual Studio project is already prepared and ready to compile. Simply go into the Build menu and hit Build Solution, and the code will be compiled. This will produce udat_on_cuda.lib in the Release or Debug folder depending on which build you select.

![](https://github.com/kjarosz/Cuda-Wndchrm/blob/gh-pages/Build%20Button.png?raw=true)

In order to build your project against Cuda Wndchrm, create an NVIDIA Cuda Project.

![](https://github.com/kjarosz/Cuda-Wndchrm/blob/gh-pages/New%20Project.png?raw=true)

Having created the Cuda Project, you must add the headers from Cuda-Wndchrm to be usable in your project. Head over to your Project's Property Pages (in the Solution Explorer, right click your Project and select Properties) and on the left select VC++ Directories. Edit the field called "Include Directories" and add the folder with the source code for Cuda-Wndchrm. Now your project can include headers from Cuda-Wndchrm.

![](https://github.com/kjarosz/Cuda-Wndchrm/blob/gh-pages/Include%20Directories.png?raw=true)

Here is a sample program running the Cuda-Wndchrm library on a folder of images passed in through the command line:

![](https://github.com/kjarosz/Cuda-Wndchrm/blob/gh-pages/Test%20Program.png?raw=true)

Before compiling this project, we must make sure all the libraries get properly linked to the project, otherwise the linker will yell at us about missing implementations. First, the static library for Cuda-Wndchrm. Go back to the Property Pages of your project and head to VC++ Directories again. First, in the upper right corner, switch to Debug configuration. Then, edit the Libraries Directory and add the output directory of Cuda-Wndchrm labeled "Debug" (typically located "Cuda-Wndchrm/Debug"). If the folder is not there, or if you wish not to compile against the debug version, omit this step. Switch the Configuration to Release and do the same thing except this time selecting the output directory labeled "Release". Now on the left side, expand the Linker section and go into Input. Switch Configuration to "All Configurations" and then edit the "Additional Dependencies" field. At the end of all the libraries included, append "udat_on_cuda.lib" (or whatever the name of the Cuda-Wndchrm project is, if you have changed it at all). Now your project ought to be ready for compiling.

After compiling we still have some leg work to do before we can run it. First, let's copy over the dll files that are required for the code to work. Head over to the folder for Cuda-Wndchrm and in the folder libs, you'll find folders labeled Debug and Release. Depending on your build, copy the contents of one of the folders, head back to the directory for your project, and paste them into the appropriate folder for your build (depending on if you're trying to run debug or release).

Secondly, we have to make sure our Cuda code does not get killed while it is running. NVIDIA's Nsight Monitor has a feature that will time out your code if it doesn't finish execution within a specific amount of time. The time is, by default (at least on my machine), set to 2 seconds, which is unlikely to grant enough time to finish any of the algorithms, so we have to either extend it or turn it off. First, start the Nsight monitor (there should be an icon on your desktop if you installed it, else just search for "Nsight"). In the tray, right click the Nsight icon and hit Options

![](https://github.com/kjarosz/Cuda-Wndchrm/blob/gh-pages/nsight-icon.png?raw=true)

In the options, the property `WDDM TDR enabled` should be switched to false in order to disable the time out mechanism. This will allow your code to run without any time constraints, which is most like what you'd like. If you wish to set the time out to a large amount instead of straight turning it off, then just set the timeout delay to a longer time

![](https://github.com/kjarosz/Cuda-Wndchrm/blob/gh-pages/nsight-options.png?raw=true)

Now you should be good to go. Specify a folder with images for processing and let the algorithms run!

[1]: https://github.com/kjarosz/new_cuda_udat/wiki/Getting-the-code
[2]: https://developer.nvidia.com/cuda-toolkit
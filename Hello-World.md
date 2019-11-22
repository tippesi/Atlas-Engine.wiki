# Hello World
In this chapter of the tutorial series we will set up the engine and all dependencies. We will compile the project for the first time and display our first text using the text renderer. In this series we will use the [Clion IDE](https://www.jetbrains.com/clion/) to demonstrate the code because it is available on all major platforms. 
## Set up
We first need to clone the repository. We will now download all the dependencies with the scripts in the dependencies folder. 
![Scripts](https://github.com/tippesi/Atlas-Engine/blob/master/wiki/tutorials/Hello%20World/scripts.png)
After we've done that we can finally open the project with Clion. 
![Clion Open](https://github.com/tippesi/Atlas-Engine/blob/master/wiki/tutorials/Hello%20World/clion_open.png)
Just select the Git repository in the dialog box. If [CMake](https://cmake.org/) is already installed the Clion should configure the project. Afterwards it will look like this:
![Clion Configure](https://github.com/tippesi/Atlas-Engine/blob/master/wiki/tutorials/Hello%20World/clion_loaded.png)
On Windows Clion might prompt that it's not possible to retrieve compiler information. In that case either install a suitable compiler (MSVC) or change the build settings in Clion to detect an already installed compiler.
## Compile
We should now be able to compile the project. Note that Clions build configuration might be set to Debug. In that case the engine will be significantly slower compared to release mode. The first time compiling the project might take a few minutes because of the dependencies. Afterwards a small window should open. Hurray, our first window!

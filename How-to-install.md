SAI is a Go engine based on Leela Zero, so everything about installation should be really similar to the father project and you can always have a look [there](https://github.com/leela-zero/leela-zero) to get a better understanding.

# Windows: use provided binaries
We provide Windows executables at the [releases](https://github.com/sai-dev/sai/releases/) page. Please note that if you want the very last version of SAI you need to [compile it](https://github.com/sai-dev/sai/wiki/How-to-install#Windows:_compile).

 Ignore the source code files and download either the GPU or the CPU version according to your hardware. The GPU version requires a graphic card and working openCL drivers. If you have a NVIDIA or AMD graphic card with recent drivers installed, you should be ok. If you have an integrated graphics chipset, such as Intel HD Graphics, you may try the GPU version, but it may happen that the CPU version is faster.

We tested SAI on Windows 7, Windows 8.1 and Windows 10 without problems.

The executables are inside zip files, together with: the required libraries; a strong network for 9x9 SAI; some small scripts for your ease.

You should decompress the zip file you downloaded in a dedicated directory and take note of its path. If are not an expert user, maybe the easiest way is to decompress the contents of the zip file in a directory `C:\sai`. After doing that, you will find three useful executables in `C:\sai`:
* `sai.exe`: the main program with SAI engine for 19x19 games;
* `sai.hta`: a GUI to launch sai.exe;
* `sai9x9.exe`: the main program with SAI engine for 9x9 games;
* `autogtp.exe`: the client used for [contributing](https://github.com/sai-dev/sai/wiki/How-to-contribute) to the distributed effort.

# Windows: compile

# Linux
We do not provide Linux binaries; instead you will have to compile them on your own.

1. Update and upgrade your installation

       sudo apt update
       sudo apt upgrade

2. Test for OpenCL support and compatibility

       sudo apt install clinfo && clinfo

If the output gives no OpenCL platform then either you don't have a GPU or you graphic card drivers are not properly installed. Correct the issue or compile the CPU version, below.

3. From a shell clone SAI git

       sudo apt install git cmake
       git clone https://github.com/sai-dev/sai.git
       cd sai
       git submodule update --init --recursive

4. Install build dependencies. The second line only if you have OpenCL working

       sudo apt install libboost-dev libboost-program-options-dev libboost-filesystem-dev zlib1g-dev
       sudo apt install opencl-headers ocl-icd-libopencl1 ocl-icd-opencl-dev

5. Prepare compiling directory and makefile

       mkdir build
       cd build
       cmake ..

6. Possibly edit the configuration file `sai/src/config.h` with a text editor of your like. You may want to compile with a different board size, by modifying the line

          static constexpr auto BOARD_SIZE = 19;

or you may want to compile for CPU only, by adding near the beginning a line

          #define USE_CPU_ONLY

7. Start the compiling process

       cmake --build .

Finally, you will find `sai` executable in `sai/build` and `autogtp` executable in `sai/build/autogtp`

The tests are also compiled, but they should not work for SAI.

# macOS

We lack macOS expertise, but [Leela-Zero instructions](https://github.com/leela-zero/leela-zero#example-of-compiling---macos) should work equally well for SAI. We report them here for completeness:

```
# Clone github repo
git clone https://github.com/leela-zero/leela-zero
cd leela-zero
git submodule update --init --recursive

# Install build dependencies
brew install boost cmake zlib

# Use a stand alone build directory to keep source dir clean
mkdir build && cd build

# Compile sai and autogtp in build subdirectory with cmake
cmake ..
cmake --build .
```
Please have a look to the Linux instructions above for changing board size and on how to test. The test program should not work for SAI.
First, you need to [install](https://github.com/sai-dev/sai/wiki/How-to-install) SAI on your computer.

# Windows
After installation, you should have the following executables:
* `sai.exe` is the main program with SAI engine for 19x19 games;
* `sai9x9.exe` is the same, compiled for 9x9 games;
* `autogtp.exe` is the client which is used for [contributing](https://github.com/sai-dev/sai/wiki/How-to-contribute) to the distributed effort.

These programs can be called by the command line. To access the command line run the `cmd` program that comes with Windows and at the command prompt give the following commands (substituting path_to_sai with the correct path):

      C:
      cd path_to_sai

Now you should be in the correct directory `path_to_sai`, and for example invoking:

    sai --help

should show SAI help.

From here you can play using a text interface. For example, invoking the script `sai9x9.bat` will immediately load SAI 9x9 with a strong network.

If you want to play a 19x19 game, you should download some network from the [SAI page](http://sai.unich.it/), put it in the same directory `C:path_to_sai` and then call the main program with suitable options. For example:

    sai -w <yournetworkfile>.gz --noponder -p 0 -v 1000

Then you will have to learn to play with a [[text interface|Playing with a text interface]] or to [[add SAI engine|Adding SAI engine to GUI program]] to [Sabaki](https://sabaki.yichuanshen.de/) or similar GUI.

# Linux
After installation, you should have the following executables: `sai` in `sai/build` and `autogtp` in `sai/build/autogtp`.

From `sai/build`, invoking:

       ./sai --help

should show SAI help.

From here you can play using a text interface. 

If you want to play a 19x19 game, you should download a network from the [SAI page](http://sai.unich.it/), put it in the same directory `sai/build` and then call the main program with suitable options. For example

    ./sai -w <yournetworkfile>.gz --noponder -p 0 -v 1000

If you want to play a 9x9 game, a strong network is available [here](http://sai.unich.it/networks/94619dea457de054503cec030269ce842c47055ba51e96db8fee841dfbaf05f9.gz). Remember that you have to compile SAI with modified config file.

Then you will have to learn how to play with a [[text interface|Playing with a text interface]] or to [[add SAI engine|Adding SAI engine to GUI program]] to [Sabaki](https://sabaki.yichuanshen.de/) or similar GUI.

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
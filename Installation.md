SAI is a go engine based on Leela-Zero, so everything about installation should be really similar to the father project and you can always have a look [there](https://github.com/leela-zero/leela-zero) to get a better understanding.

# Windows
We provide some Windows executables at the [releases](https://github.com/sai-dev/sai/releases/) page. Ignore the source code files and download either the GPU or the CPU version according to your hardware. The GPU version requires a graphic card and working openCL drivers. If you have a NVIDIA or AMD graphic card with recent drivers installed, you should be ok. If you have an integrated graphics chipset, such as Intel HD Graphics, you may try the GPU version, but it may happen that the CPU version is faster.

The executables are inside zip files, together with the required libraries, a strong network for 9x9 SAI and some small scripts for your ease.

You should decompress the zip file you downloaded in a dedicated directory and take note of its path. If are not an expert user, maybe the easiest way is to decompress the contents of the zip file in a directory `C:\sai`. We will work on this assumption.

You will find three useful executables inside the zip file:
* `leelaz.exe` is the main program with SAI engine for 19x19 games
* `leelaz9x9.exe` is the same, compiled for 9x9 games
* `autogtp.exe` is the client which is used for contributing to the distributed effort

These programs can be called by the command line. To access the command line run the `cmd` program that comes with Windows and at the command prompt give the commands

      C:
      cd sai

Now you should be in the correct directory, and for example invoking

    leelaz --help

should show SAI help.

From here you can play from a text interface. For example invoking the script `sai.bat` will immediately load SAI 9x9 with a strong network.

If you want to play a 19x19 game, you should download some network from the [SAI page](http://sai.unich.it/), put it in the same directory `C:\sai` and then call the main program with suitable options. For example

    leelaz -w <yournetworkfile>.gz --noponder -p 0 -v 1000

When you are playing with a go engine from its console interface, as in this case, there are a handful of standard commands that you may want to try. (More information [here](https://www.lysator.liu.se/~gunnar/gtp/)). For example

    play b c3
    genmove w
    go
    komi -10.5
    list_commands
    exit

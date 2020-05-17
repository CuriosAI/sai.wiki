First, you need to [install](https://github.com/sai-dev/sai/wiki/How-to-install) SAI on your computer.

SAI, like Leela Zero, is only a GTP engine, and **does not include a GUI to play**. This means that you can play using the command line with a text interface and [GTP commands](https://www.lysator.liu.se/~gunnar/gtp/), or you need to setup a GUI to work with SAI. Common Go GUI are [Lizzie](https://github.com/featurecat/lizzie) and [Sabaki](https://sabaki.yichuanshen.de/).

* [[Playing with a text interface]].
* [[Playing with Lizzie]].
* [[Playing with Sabaki]].

1. Start a command prompt (Windows) or a shell (Linux).
2. `cd` where the SAI executables is - for instance, if you are in Windows and have followed the instructions in [[How to install]], the command is `cd c:\sai`.
3. Launch SAI text interface with `.`



# Windows: binaries
After installation, you should have `sai.exe` in `C:\sai`. To run it from the command line: To access the command line run the `cmd` program that comes with Windows and at the command prompt give the following commands (substituting path_to_sai with the correct path):

      C:
      cd path_to_sai

Now you should be in the correct directory `path_to_sai`, and for example invoking:

    sai --help

should show SAI help.

From here you can play using a text interface. For example, invoking the script `sai9x9.bat` will immediately load SAI 9x9 with a strong network.

If you want to play a 19x19 game, you should download some network from the [SAI page](http://sai.unich.it/), put it in the same directory `C:path_to_sai` and then call the main program with suitable options. For example:

    sai -w <yournetworkfile>.gz --noponder -p 0 -v 1000

Then you will have to learn to play with a [[text interface|Playing with a text interface]] or to [[add SAI engine|Adding SAI engine to GUI program]] to [Sabaki](https://sabaki.yichuanshen.de/) or similar GUI.


16. double click on `sai.hta` in msvc folder, fill with your credentials and run!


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
## Introduction

MexCGNS is easy to install. Simply download the gzipped tar file [mexcgns3.tgz](https://github.com/mexcgns/mexcgns/archive/master.tar.gz), untar it into your work directory (e.g., using the command `tar zxvf mexcgns3.tgz` on UNIX), and then run the `startup_mexcgns` script in MATLAB/Octave.

You need to run the `startup_mexcgns` script every time you launch MATLAB/Octave. It  adds the mexCGNS directories into the path. When you run `startup_mexcgns` for the first time, the script automatically compiles the MEX functions and performs some tests to make sure mexCGNS is installed correctly.

### Installing mexCGNS on UNIX

MexCGNS should work for MATLAB/Octave on most UNIX systems, including Linux, Mac OS X, Solaris, etc. Simply run the `startup_mexcgns` script.

### Installing mexCGNS on Microsoft Windows

On Microsoft Windows, mexCGNS requires MATLAB and Microsoft Visual C++. After installing Visual C++, just run `mex -setup` in MATLAB to choose Visual C++ as the compiler, and then build mexCGNS using `startup_mexcgns`.


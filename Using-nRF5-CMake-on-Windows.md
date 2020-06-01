# Using nRF5 CMake on Windows

Although using nRF5 CMake on Windows does not differ significantly from using it on Linux or Mac, there are few thing worth
mentioning in order to avoid potential problems.

Please use Windows CMake binary available from its official website: https://cmake.org. For instance, please
do NOT use CMake from Cygwin repositories even when invoking CMake from Cygwin shell (more on that later). Additionally,
make sure that the CMake binary is available from your PATH variable.

When using nRF5 CMake on Windows, we highly recommend using [Ninja](https://github.com/ninja-build/ninja) as the build system.
There are prebuilt Ninja binaries available for Windows.

Regarding the `cmake-gui.exe` utility available on Windows, while it should be possible to configure and generate a
nRF5 CMake project this way, we do not support it directly. We encourage you to invoke CMake directly from the command line.

## Running CI locally on Windows (Cygwin)

Currently, we do not run CI scripts (available in the `ci` directory) on Windows-based CI pipelines. However, these scricts
can be run locally on Windows with very little effort. The benefits of doing that are automatic download of required software
(GNU Arm Embedded toolchain and nRF5 SDK), the ease of building provided examples, testing for multiple configurations
(board, SDK version etc.) or simple making sure that nRF5 CMake works correctly in your environment.

Since our CI infrastructure consists mostly of bash and Python scripts, we utilize Cygwin to be able to run it in on Windows.
Running CI scripts requires some dependencies to be installed (and visible from you PATH variable) which are listed
in the `ci/scripts/common/check_deps.sh` script. When using Cygwin, most of these dependecies should be installed using
the Cygwin Setup utility. However, it is important that you use the official CMake binary for Windows (not the one
available as a Cygwin package). Also, if you already use Python 3 on Windows, when running Python CI scripts you have to use
Python 3 from the Python Cygwin package. Such setup is necessary to avoid conflicts caused by line endings (LF vs CRLF),
path format etc. Please make sure that you use the most recent versions of both CMake and Python 3.

You can have both official and Cygwin-package version of CMake and Python installed alongside each other. In such case,
you have to ensure that the PATH entry of the version you intend to be using precedes the other. Verify which version
will be used in Cygwin by using `which` command in Cygwin console e.g. `which cmake`, `which python3.8`.

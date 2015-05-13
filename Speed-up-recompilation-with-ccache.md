**ccache** is a compiler cache designed to speed up subsequent compilations when it detects the same code is being recompiled.

You will have to install [ccache](https://ccache.samba.org/) in your favorite Linux flavor using the package manager, along with all the other software needed to compile TFS, such as CMake and GCC.

Once you have installed all the required software, create a directory with the name "build" or clean your previous one (remove everything except configuration and data) and enter it. Now, run the following line if using bash or zsh:

	CXX="ccache g++" CCACHE_SLOPPINESS="pch_defines,time_macros" cmake ..

Or if using fish:

	set -x CXX ccache g++
	set -x CCACHE_SLOPPINESS pch_defines,time_macros
	cmake ..

Then just compile using `make` as you would do before.

The first compilation will take the same amount of time as before. Subsequent compilations of the same code can take up to 15x less time to build. For instance, compiling in an i7 processor with 4 cores and 5 jobs:

###### Without ccache:

	real 113.68
	user 285.67
	sys 14.81

###### With ccache:

	real 7.32
	user 13.10
	sys 1.77

Times are measured in seconds.